# Guard the php-fpm reload by default (3.11.0)

## Why

`systemctl reload` only signals php-fpm and returns 0. If the configuration is refused, the
master dies seconds later with the deploy already green. 3.10.0 added a test and a check for
this, both off unless a project set them. From 3.11.0 they are on wherever
`app_restart_phpfpm` is true.

## What changes

Example: an inventory with only `app_restart_phpfpm=true` and
`app_phpfpm_service_name=php-fpm`.

- Before the release switch, as the first step of `before_symlink.yml`, the wrapper runs
  `sudo -n php-fpm -t`. Exit 78, php-fpm's own refusal, stops the deploy with the old release
  still live. If the test cannot run (program not found, `sudo` refused), it is skipped with
  a message and the deploy continues.
- The test is first in that hook because the hook can also change things outside the release
  (a Doctrine schema update), and a refused configuration should stop the deploy before them.
- After the reload the wrapper waits 15 seconds and fails unless the unit is active.
- `app_phpfpm_test_command` now defaults to `php-fpm -t` and `app_phpfpm_reload_wait` to
  `15`. A command a project sets itself must exit 0, as in 3.10.0.
- A deploy that reloads php-fpm takes 15 seconds longer.

## How to switch it off

`app_phpfpm_test_command=""` skips the test. `app_phpfpm_reload_wait=0` skips the wait and
the check. Both together give the 3.10.0 behaviour. An empty or null command and a wait of 0
mean "off", as they did in 3.10.0.

## Not included

Rollback is unchanged. The program and the wait are not detected from the server: a project
with another program name or another `process_control_timeout` sets the two settings.

## How it is proven

- `ansible-playbook --syntax-check` on `deploy.yml`.
- A local run of the real hook files against localhost, with stand-ins for `sudo`, `php-fpm`
  and `systemctl`, covering: accepted (continues), refused with 78 (stops before the switch),
  cannot run (skipped, continues), a project's own command failing (stops before the switch),
  unit not active after the wait (fails), each off value, and the default wait.
- The first staging deploy of a project that reloads php-fpm must show the test run, not
  skipped.
