# Running a hub

The hub is the server the companion app pushes to. This is how to run one
for yourself or your band. It assumes no knowledge of this repository — the
three files in [`deploy/`](../deploy) are all you need, and you can copy them
out and throw the rest away.

## What it needs

- A machine with Docker and the compose plugin, reachable from the internet
  on ports 80 and 443.
- A domain name whose A (and AAAA, if you have v6) record already points at
  it. This has to be true *before* the first start: Caddy proves control of
  the name over those two ports, and Let's Encrypt limits how often you may
  fail at that for the same domain.
- About 512 MB of RAM. Scores are small — git stores a hundred versions of a
  full arrangement in a couple of megabytes, because the `.gp` container is
  written uncompressed for exactly that reason (see
  [ADR 0006](adr/0006-the-hub-serves-git-itself.md)).

Not needed: a database server, an object store, a git host. The hub serves
git itself, out of a directory.

## Install

```bash
cp -r deploy /srv/orphee-hub && cd /srv/orphee-hub
cp .env.example .env
```

Edit `.env`: `HUB_DOMAIN` is the name your musicians will paste into the app,
`HUB_ACME_EMAIL` is where certificate-expiry warnings go. Set `HUB_VERSION`
to a release, without the `hub-v` of its git tag (`0.1.0`), rather than
leaving it at `latest`, so that a `pull` cannot change the version under you
unattended. Then:

```bash
docker compose up -d
```

If the pull answers `denied`, that version was never published or its package
is still private: see [Publishing a release](#publishing-a-release).

Two containers come up. The hub migrates its database before it listens, so
the first health check can arrive before it is answering — Caddy waits for
healthy, and that is deliberate: it asks for the certificate on the first
request, and a failed challenge counts against the same weekly limit.

Confirm it:

```bash
curl https://<your domain>/health
```

`{"status":"ok"}` means the certificate was issued and the hub is behind it.
If it hangs instead, `docker compose logs caddy` will name the challenge that
failed — almost always DNS that has not propagated yet.

## Making the first account

Open `https://<your domain>` and sign up. That also makes your band, named
after the part of your email before the `@`. Rename it from the band menu in
the header before you invite anyone.

**Signup is open.** Anyone who finds the address can make an account and a
band of their own. They cannot see yours, but they can use your disk.

Then, still in the browser:

1. **New song** adds one. Give it a Guitar Pro file there and it has its score
   and first version already.
2. **Clone**, in the song list, opens the companion (see the next section),
   which asks where to save that score.
3. To sync a file the companion already tracks, make the song *without* a
   file, then **Add a score**, again without one. Paste the three values the
   hub shows next into the companion's **Set up sync** dialog.

The hub shows those values after every new score, and only once: the database
keeps just a hash of the token. Losing them loses nothing, because **Clone**
gives each computer its own.

## Connecting the companion

Each musician installs the newest `companion-v*` release, as
[companion-release.md](companion-release.md) describes. It has to be newer
than 0.1.0, which predates the rename to Orphée and ignores the `orphee://`
links this hub sends.

On first launch it asks for the hub's address: `https://<your domain>`. **Sign
in with the browser** opens the hub, and **Connect** there finishes it. Until
someone signs in, their saves are not recorded.

Signed-in computers are listed under your songs on the hub, where
**Disconnect** signs one out.

## Inviting the band

**Invite** in the header makes a link. Each link works once and for seven
days, so make one per person. Whoever accepts can open and save to every score
in the band.

Signup is limited to five an hour per address. Five people signing up on the
same wifi at rehearsal is the limit, and the sixth waits.

## Turning on landing

A new hub does not merge branches into a song. Landing one is a dry run: the
hub works out the merge, says whether it would be clean, and writes nothing.
[ADR 0008](adr/0008-the-hub-parses-scores-and-merges-them.md)
asks for that until the merges have been checked against your own scores.

When you trust them, add this to the hub's `environment` in
`docker-compose.yml`. In `.env` it would do nothing, because compose passes
the hub only what that block lists.

```yaml
      MERGE_WRITES: 'true'
```

Then `docker compose up -d hub`.

## Upgrading

```bash
cd /srv/orphee-hub
# Edit HUB_VERSION in .env to the new release, then:
docker compose pull hub && docker compose up -d hub
```

Migrations run at boot, so there is no separate step and no window where the
schema and the code disagree. Take a backup first anyway: a migration that
drops a column is not reversible by downgrading the image.

## Backing up

Everything the hub owns is the `hub-data` volume:

- `/data/hub.sqlite` — accounts, sessions, bands, songs, their activity,
  token hashes.
- `/data/git-repos` — the scores themselves, one bare repository each.

**Back the two up together.** They are not independent: a score row whose
repository is missing is broken in a way no migration repairs, and a
repository with no row is unreachable. That is the cost ADR 0006 accepted in
exchange for git doing the versioning.

**Stop the hub first.** A live copy is not safe to take: SQLite is in WAL
mode, so a database copied mid-write can come back torn, and a repository
copied mid-push can come back with a ref pointing at objects that are not
there yet. The stop costs a few seconds, and a push that arrives during it is
retried by the companion on its own — the app is built so that the network
failing never loses a version.

```bash
docker compose stop hub
docker run --rm \
  -v orphee-hub_hub-data:/data:ro \
  -v "$PWD/backups:/backup" \
  docker.io/alpine tar czf "/backup/hub-$(date +%F).tar.gz" -C /data .
docker compose start hub
```

Then copy that tarball somewhere that is not this machine. The volume name is
`<compose project>_hub-data`, and the project is named `orphee-hub` in the
compose file, which is why it does not change if you rename the directory.

## Restoring

Onto an empty volume, with the hub stopped:

```bash
docker compose stop hub
docker run --rm \
  -v orphee-hub_hub-data:/data \
  -v "$PWD/backups:/backup:ro" \
  docker.io/alpine sh -c 'rm -rf /data/* && tar xzf /backup/hub-YYYY-MM-DD.tar.gz -C /data'
docker compose start hub
```

Restore onto the same version of the image that took the backup, or a newer
one — migrations run forward at boot. An older image will not read a database
that a newer one has migrated.

Musicians do not have to do anything after a restore. The clone url, the
username and the token all still work, because all three are derived from
values that came back with the backup. A version pushed after the backup was
taken is still in the companion's own repository on their Mac and is pushed
again on the next attempt.

## Publishing a release

Pushing a `hub-v1.2.3` tag builds and publishes
`ghcr.io/benjaminlesieux/orphee/hub` for `linux/amd64` and `linux/arm64`, tagged
`1.2.3`, `1.2`, `1` and `latest`. The git tag carries the `hub-v` prefix
because the companion app ships out of the same repository and will want its
own version sequence; the image tag does not. From an up-to-date `main`:

```bash
git tag hub-v0.1.0 && git push origin hub-v0.1.0
```

**The first release needs one more step.** GitHub creates the package private,
even for a public repository, and a server that is not logged in cannot pull
it. Once the workflow has finished, open the package's settings on GitHub and
change its visibility to public. Later releases keep that setting.

A fork can publish its own by running the same workflow — it derives the
image name from the repository rather than hardcoding one — and then pointing
`HUB_IMAGE` at it.

The arm64 image is built on amd64 hardware under emulation, so a release
takes a while. Only the dependency install is genuinely per-architecture:
the JavaScript is built once by Nx before the image build starts, and the
Dockerfile compiles nothing.

## What this deployment does not do

- **It does not scale to a second replica.** The data directory is
  authoritative and git's own locking assumes one machine owns it. Two hubs
  behind a load balancer would corrupt repositories. Vertical growth and a
  bigger disk is the whole story for now.
- **There is no password reset and no email of any kind.** The hub sends
  nothing, so a forgotten password is a database edit.
- **There are no quotas.** Score creation is rate-limited to thirty an hour
  per address, which stops a loop but not a determined person filling your
  disk. Run this for people you know.
- **Backups are yours to schedule.** Nothing here runs on a timer.
