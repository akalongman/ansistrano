# Slack message when a deploy fails (3.13.0)

## Why

The wrapper tells Slack about a successful deploy and says nothing about a failed one.
`ansistrano.deploy` 4.7.0 added `ansistrano_on_failure_tasks_file`, a hook that runs when a
deploy fails.

## What changes

- `requirements.yml` pins deploy 4.7.0. The README and `CLAUDE.md` follow.
- `vars/defaults.yml` binds the hook to the new `config/on_failure.yml`, which sends one red
  message when `app_slack_token` is set. Example: the cache step fails on `web2`, and `web1`
  is stopped because of it. The message names `web2` only:

  > **Deploy Shop (production) failed on web2**
  > `Deployment failed in task APP | Recreate Config Cache: non-zero return code`

- Every server first records its own error, then one Slack task reads all of them. The task
  runs once and can run for `web1`, which only knows that another server failed.
- The text is cut at 1000 characters, and Slack's special characters are escaped, so an error
  that holds `@here` notifies nobody. The message for a successful deploy does not change.

## How to switch it off

Set `ansistrano_on_failure_tasks_file: empty.yml` in the project vars file, or keep the role
at 4.6.x, which ignores the hook.

## Not included

- The output of a failed command. The role passes on the task and its error only, and for a
  command that is often just "non-zero return code".
- Failures outside the role: before Ansible starts, or a server that cannot be reached when
  the deploy starts. The CI job sees those.

## How it is proven

Local deploys to two directories standing in for two servers, on ansible-core 2.16, 2.17, 2.21
and 2.22, with the real Slack module talking to a local stand-in for Slack: a normal deploy, a
failure on either server, on both and after the switch, a lost connection, special characters
in the error, a `no_log` task, Slack being down, no token with the Slack module missing, and
the older roles 3.14.0 and 4.6.2.
