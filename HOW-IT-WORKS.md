# How npm-sync works

This page explains what npm-sync does during a sync and why it was built that way. To install and configure it, see the [README](README.md).

## Principles

- **The master is the only source of truth.** Sync goes one way. Everything on a backup either comes from the master or is removed, so a backup is never a mix of two configurations. Hosts you exclude with `excludeDomains` are the only exception.
- **No state of its own.** npm-sync keeps no database. Each run reads both sides and works out the differences again. Certificate copies carry a tag in their name, and everything else is matched by name or domains. Deleting npm-sync or moving it to another machine loses nothing.
- **Fail closed.** If an object can't be synced safely, it is skipped and reported, never synced in a weaker form. For example, a host is never put on a backup without the access list that protects it on the master.
- **Only write what changed.** Every host write makes NPM reload nginx, so unchanged hosts are never written. Access lists with users are the one exception (see [Access lists](#access-lists)).

## A run, step by step

1. **Read the master**: its version, then its certificates, every host type and its access lists. If the master can't be read, the whole run stops and no backup is touched.
2. **For each backup, one after the other:**
   1. Read the backup and plan every change in advance.
   2. Run the [safety checks](#safety-checks). If one fails, nothing is written to this backup.
   3. Copy new certificates and refresh changed ones.
   4. Create and update access lists.
   5. Sync hosts in three passes, each covering all host types: **delete**, then **update**, then **create**.
   6. Reload nginx if refreshed certificates need it.
   7. Clean up: delete certificate copies and access lists the master no longer has.
3. Record the result of every object, for the dashboard, logs, metrics and `/readyz`.

**Why this order.** Certificates and access lists come first, because hosts refer to them by ID, and the backup's IDs only exist once they have been created. Within hosts, all deletes run before any create. NPM won't let two hosts share a domain, even across proxy, redirection and 404 hosts, and a domain can move from one type to another on the master. Cleanup runs last, after hosts have moved off the old objects.

A failure on one backup never affects the others. A failure on one object is recorded and the run moves on, unless `continueOnError: false` is set, which stops that backup's run.

## Certificates

**Backups never issue certificates.** While the master is up, a backup gets no traffic for its domains, so it couldn't pass an HTTP challenge. A DNS challenge would need the DNS provider's API token, and NPM never returns those through its API. Instead, npm-sync copies the certificate files from the master. The backup's NPM sees each copy as an uploaded ("custom") certificate and never tries to renew it.

**Copying a Let's Encrypt certificate:**

1. Download the files from the master (`GET /api/nginx/certificates/{id}/download`). They are held in memory only and wiped after use.
2. On the first copy only, create an empty custom certificate on the backup.
3. Upload the files to it. Uploading again replaces the files and keeps the same ID, so hosts don't have to change when a certificate is renewed.
4. NPM's upload does **not** reload nginx, so a backup would keep serving the old certificate. If no host write in the run already reloaded nginx, npm-sync saves one enabled host that uses the refreshed certificate again, unchanged. NPM then regenerates that host's config and reloads nginx.

**Finding copies again.** Each copy is named `<master name> [npm-sync:<master id>]`. npm-sync can't match copies by domain, because NPM's upload replaces a certificate's domain list with the certificate's common name. The tag is the only link between a copy and its master certificate, so copies must not be renamed. NPM can't rename certificates, so a copy keeps the name it was created with.

**When a copy is refreshed:**

- the copy is unusable, because its upload failed or it has expired. Hosts are never pointed at an unusable copy;
- the master's expiry date differs from the copy's, which happens exactly when the master renews;
- for custom certificates, the certificate files differ, so a re-upload with the same expiry is still picked up.

Otherwise nothing is downloaded, so a routine run handles no key material. NPM stores expiry dates in local time, so the master and backups must use the same `TZ`. Otherwise every run looks like a renewal.

**Custom certificates on the master.** The download endpoint refuses certificates you uploaded by hand. Up to v2.16.0, though, NPM returns their files, private key included, in the certificate list, and npm-sync copies them from there. NPM considers this a bug ([#5128](https://github.com/NginxProxyManager/nginx-proxy-manager/issues/5128)) and removed it after v2.16.0 ([#5891](https://github.com/NginxProxyManager/nginx-proxy-manager/pull/5891)). With a newer master:

- an existing copy keeps being used, but it no longer follows changes on the master;
- a certificate without a copy can't be copied. Hosts that use it are synced **without TLS** and marked `degraded`. Serving the host without TLS was chosen over leaving it out entirely, so the backup can still take over, and the problem is visible on the dashboard.

**Certificates npm-sync didn't create** (no tag) are never modified or deleted. Synced hosts never use them, and deleting one could destroy a key that exists nowhere else.

## Hosts

Proxy hosts, redirection hosts and 404 hosts are **matched by their set of domains**, ignoring case and order. Streams have no domains of their own, so they are matched by incoming port together with their TCP/UDP flags. If several backup hosts match, the one with the lowest ID is used and the others are deleted.

For each master host, npm-sync builds the payload the backup should have and rewrites the references in it:

- **Certificate**: the backup's copy. If there is no usable copy, the host is synced without TLS and marked `degraded`.
- **Access list** (including on custom locations): the backup's copy. If the list couldn't be synced, the host is **skipped**, never synced unprotected.
- **Meta**: status fields that NPM writes itself are dropped, so they don't cause an update on every run.

A host is written only if this payload differs from what the backup has. Disabled hosts stay disabled. Redirection hosts, 404 hosts and streams can only be enabled or disabled through separate NPM endpoints, which npm-sync calls when needed.

**Domain changes.** Because matching uses the exact domain set, a host whose domains change on the master is deleted and created again within the same run. An update therefore never changes domains and can't collide with another host.

**Skipped hosts are left in place.** If a master host is skipped, for example because of its access list, the matching backup host is not deleted. A temporary problem doesn't take a host down on the backup.

## Access lists

Access lists are matched by name. Their settings, client rules (in order, because nginx applies them in order) and users are copied. If two lists on the master share a name, neither is synced, and hosts that use them are skipped, because npm-sync can't tell which one a backup list corresponds to.

**Passwords come from npm-sync's config.** NPM never returns basic-auth passwords, so each one has to be configured in npm-sync. A list with a user that has no configured password is not synced, and its hosts are skipped.

NPM does return a *hint* for each password: its first character, followed by one `*` per remaining character. npm-sync computes the same hint from each configured password. If the hints differ, the configured password is wrong, and the list is handled like one with a missing password. A matching hint doesn't prove the password is right, but it catches most typos and stale values.

**Passwords are sent on every run.** A new password with the same first character and length has the same hint, so a change can't always be detected. A backup that quietly keeps an old password would only be noticed during a failover. So every run sends every configured password, and access lists with users show as `updated` every time. Each of those writes makes NPM reload nginx on the backup, which costs little at the default schedule. Lists without users are written only when they differ.

**Cleanup never removes protection.** Deleting an access list in NPM silently removes it from every host that uses it. Cleanup therefore never deletes a certificate copy or access list that a host on the backup still uses, for example after that host's update failed. It tries again on the next run.

## Excluded domains

`excludeDomains` is for hosts that should exist on only one side. A host is excluded if **any** of its domains matches **any** pattern. Patterns are case-insensitive, `*` matches anything including dots, and `?` matches one character. `*.example.com` doesn't match `example.com` itself.

- Excluded master hosts are not synced, and excluded backup hosts are never updated or deleted.
- Streams have no domains and are not affected.
- Certificates and access lists are not filtered. A wildcard certificate is still copied for the hosts that are synced.
- If an excluded backup host holds a domain that a synced host needs, NPM rejects the create, and the error names the excluded host.

## Safety checks

Before writing anything to a backup:

- **Empty master.** If the master returns no objects of a type while the backup has some, the backup's run is aborted. This guards against a master that was reset, misconfigured, or returned an unexpectedly empty response. Without this check, strict follow would wipe the backup. Set `allowEmptyMaster: true` for one run if you really deleted everything of a type.
- **Delete limit.** If a run would delete more than `maxDeletes` objects (default 10) on one backup, that run is aborted. A domain change counts as a delete.
- **Same instance.** npm-sync refuses to start if a backup URL points to the master. Host names are compared after resolving them, so two names for the same machine are also caught.
- **Dry run.** `dryRun: true` plans and reports everything as "would be …" and writes nothing.

## Failures and retries

NPM's API can fail for a moment, for example while it reloads nginx. Connection errors, timeouts and HTTP 502/503/504 are retried up to 3 times (after 1 s, then 2 s). Other 4xx errors are not retried, because sending the same request again would get the same answer. On a 401, npm-sync logs in again once.

A request that timed out may still have succeeded, so retries are made safe:

- Updates and uploads are sent again as they are, because the result is the same.
- A delete that answers `404` on a retry counts as done.
- A create is **never** sent again blindly. npm-sync first checks whether the object now exists.

**Two-factor authentication** isn't supported. NPM answers the login with a 2FA challenge instead of a session token, and npm-sync reports a clear error. Use a dedicated NPM user without 2FA.

## NPM versions

The minimum is v2.9.9, the first release with the certificate download endpoint. npm-sync is tested with v2.16.0. NPM has no LTS releases, and the fields of its objects change between versions, so the master and backups should run the **same image tag** and be upgraded together. npm-sync warns when versions differ, and refuses to copy certificates to or from an instance older than the minimum. Forks such as NPMplus differ in authentication and API, and are not supported.

## Readiness

`/readyz` reports `200` only if the last run succeeded for every backup: no backup run was aborted and no object ended in `error`. A host skipped because of its access list counts as an error, because the backup is then missing that host or has an out-of-date copy of it. `degraded` hosts (synced without TLS) don't count. They still work, and they are shown on the dashboard and in the metrics.

## Security

- **Private keys pass through npm-sync** while certificates are copied. They are held in memory only, never written to disk or logged, and zeroed after use. Keep npm-sync and the NPM admin ports on a trusted network, or use `https://` URLs.
- Passwords, tokens and certificate contents are never logged.
- The web UI and API can start runs that write to every backup. Basic auth protects them when it's configured. Cross-site `POST` requests are rejected, so another website can't start a run through your browser.
- The Docker image runs as a non-root user on a distroless base.

## Known limitations

- Custom certificates can't be newly copied from a master running a release after v2.16.0 (see [Certificates](#certificates)).
- The master and backups must use the same `TZ`.
- Two NPM instances behind one reverse proxy, on the same address and port, look like the same instance to the same-instance check.
- NPM users with 2FA are not supported.
