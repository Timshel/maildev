## 3.3.10

- Upgrade dependencies

## 3.3.9

- Upgrade dependencies
- Remove angular-cookie use localStorage to store last replyTo

## 3.3.8

- Upgrade dependencies

## 3.3.7

- Upgrade dependencies
- `npm audit` still report issues with:
  - `braces` [vuln](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm) the author [comment](https://github.com/micromatch/braces/issues/70#issuecomment-5995348316)
  - `sprintf-js` [vuln](https://github.com/advisories/GHSA-hp3w-g68c-fv3c) rejected on [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/cve-2026-97058)

## 3.3.6

- Upgrade dependencies

## 3.3.5

- Upgrade dependencies

## 3.3.4

- Upgrade dependencies
- run tests on nodejs 26

## 3.3.3

- Fix typescript version in docker image

## 3.3.2

- Upgrade dependencies

## 3.3.1

- Upgrade dependencies
- Drop node 20 support

## 3.2.21

- Missed version update, release for cleanup

## 3.2.20

- Upgrade dependencies

## 3.2.19

- Upgrade dependencies
- Fix in memory `read` status (Lost on restart or when calling `/reloadMailsFromDirectory`)

## 3.2.18

- Upgrade dependencies
- Upgrade app dependencies
  - Angular `v1.2.32`
  - Socket.IO `v4.8.3`
- Remove SASS preprocessing/dependency
- Include only needed Font-Awesome icons

## 3.2.17

- Updgrade dependencies

## 3.2.16

- Updgrade dependencies

## 3.2.15

- Fix race condition
  MailServer.handleDataStream compute size instead of using stat
- Updgrade dependencies

## 3.2.14

- Remove `--omit=dev` from release

## 3.2.13

- Fix parallel consumption (parsing and writing) when receiving an email
- Updgrade dependencies
- Add `--omit=dev --ignore-scripts` to `npm ci` when applicable

## 3.2.12

- User Node 24 when building release for both Npmjs and Docker

## 3.2.11

- Release with new npmjs flow

## 3.2.10

- Fix content scroll
- Upgrade dependencies

## 3.2.9

- Thx to @mazzz1y for mail loading improvements
- Correctly await in `reloadMailsFromDirectory` and debounce it
- When reloading mail
  - emit a delete all event
  - chunk the concurrent email loading

## 3.2.8

- Upgrade dependencies
- Fix basic auth (https://github.com/Timshel/maildev/pull/9)
- Fix boolean env variable parsing
- Make logger `silent` and `verbose` more coherent

## 3.2.7

- Upgrade dependencies

## 3.2.6

- Upgrade dependencies

## 3.2.5

- Upgrade dependencies

## 3.2.4

- Fix docker image (upgrade to node 20).

## 3.2.3

- Upgrade dependencies
- Drop node 18

## 3.2.2

- Switch to use strict version in dependencies (Will update later on).
- Use `npm ci` in Dockerfile

## 3.2.1

- Upgrade dependencies
- Activate Outgoing if `outgoingHost` is set.
- Fix relay sender

## 3.2.0

- Upgrade dependencies (express, commander ...)

## 3.1.6

- YA Dummy release to test publishing

## 3.1.5

- Dummy release to test publishing

## 3.1.4

- Dummy update for npmjs

## 3.1.3

- Add socket cors configuration (default is `*`, `MAILDEV_WEB_DOMAIN` to configure)

## 3.1.2

- Fix README dependencies example

## 3.1.1

- Rename package to `@timshel_npm/maildev` for npm publishing

## 3.1.0

- Add `MailBuffer.expect` similar to `next` but with a timeout.
- Upgrade dependencies

## 3.0.5

- Update dependencies
- Fix date display in email list
- Improve webapp performance, stop reading complete emails to display email list.
  - Refreshing the webapp was alsmost impossible with thousands of emails
  - :warning: the search filter will not work on email body anymore

## 3.0.4

- MailBuffer.next correctly remove filter
- Update dependencies

## 3.0.3

- ParsedMail empty addresses fields (to, from, cc, bcc, replyTo) should returm empty arrays

## 3.0.2

- Fix reported version

## 3.0.1

- Update dependencies

## 3.0.0-rc3

- Set and create the `MAILDEV_MAIL_DIRECTORY` to `/tmp/maildev` in the docker image to prevent issues with named volume.

## 3.0.0-rc2

- Fix single mail deletion
- Fix https key and cert arguments

## 3.0.0-rc1

- Stop writing attachments to disk (Should fix: https://github.com/maildev/maildev/issues/467).
- Add `MailBuffer` to easily wait for a specific mail
  ```ts
  const buffer = mailServer.buffer("totot@gmail.com");
  const welcome = await buffer.next((m) => m.subject.startsWith("Welcome"));
  ```

## 3.0.0-rc0

- Remove vendored mailparser to use https://github.com/nodemailer/mailparser
  Tried to keep a similar format for `email` but:
    - Default encoding is utf-8
    - Issues with `uuencode`
  	- Custom headers in Quoted-printable are not converted.
  	- Only the last occurence of a header is used.
  		- apply to `in-reply-to` which [rfc5322](https://www.rfc-editor.org/rfc/rfc5322) list at max=1
    - Inline attachment are not added in HTML (was `<div class="mailparser-attachment">`).
    - No mbox support
    - Attachment are not streamed anymore, but use `Buffer`.
    - Mail format is now defined in [type.ts](src/lib/type.ts)
- Converted most the lib to Typescript
- Stopped stoing all mails in memory, keep only the enveloppe and read the rest from disk
- Exposed more event listener methods from `EventEmitter`
- Added some Async support
- `mailEventSubjectMapper` allow to define custom event `subject` (by default use the first recipient)




