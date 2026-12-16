# Support ansistrano.deploy 4.6.0 (3.12.0)

## Why

The wrapper pins `ansistrano.deploy` 3.14.0. Three things stand in the way of 4.6.0:

- Since 4.4.0 `ansistrano_release_path` is a plain string, not a command result. Eight task
  files here read `ansistrano_release_path.stdout`, so a deploy fails before the switch.
- Since 4.1.0 a failed deploy removes its unfinished release, and the role marks a release as
  live only in a separate task after the switch. `deploy.yml` sets `any_errors_fatal: true`,
  so when the switch fails on one host, the hosts that did switch also run that removal and
  lose their live release.
- ansible-core 2.16 ignores `any_errors_fatal` inside the `rescue` block that role 4.1.0
  introduced (fixed in 2.17). A server whose build failed no longer stops the others from
  switching.

## What changes

- `vars/defaults.yml` gains `app_release_path`, which reads either form. The eight files use it.
- `config/before_symlink.yml` gains a check before the switch: each server records that it
  built the release, and the deploy fails on every server unless all of them did.
- `config/before_symlink.yml` ends with a step that sets `ansistrano_release_activated` to
  true. Example: `r1` is live on two hosts and `r2` is being deployed.
  - A build step fails: `r2` is removed on both, `r1` stays live.
  - The switch fails on one host: `r2` stays on disk on both, and each host keeps serving the
    release its `current` points at.
- `requirements.yml` pins deploy 4.6.0 and rollback 4.1.0. The README and `CLAUDE.md` follow,
  with the new minimum, ansible-core 2.16.
- Both role versions keep working, because `ansible-galaxy install -r` leaves an installed
  older role in place. Moving a machine to 4.6.0 takes `--force`.

## How to switch it off

Pin `ansistrano.deploy` 3.14.0. The last step then sets a variable that the role never
reads, and the check before it only repeats what `any_errors_fatal` already does there.

## Not included

The failure notification (`config/on_failure.yml` is bound to no hook) is a separate change.
`ansistrano_keep_failed_release` needs no support here: a project sets it in its vars file.

## How it is proven

- `ansible-playbook --syntax-check` on the three playbooks.
- Local deploys to two directories standing in for two hosts, on roles 3.10.0,
  3.14.0 and 4.6.0 and on ansible-core 2.16, 2.17 and 2.21: a normal deploy, a build step
  failing on one host, and the switch failing on one host.
- The first staging deploy of a consuming project on 4.6.0.
