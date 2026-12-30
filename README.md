# .github

This repository holds the organization profile of OpenRoSDE and the default community health files of every repository of [https://github.com/openrosde](https://github.com/openrosde).
A repository that holds a file of the same name, such as its own `CONTRIBUTING.md`, uses that file instead.

## 📁 Contents

| Path                               | Contents                                                                          |
| ---------------------------------- | --------------------------------------------------------------------------------- |
| `profile/README.md`                | Profile shown on [https://github.com/openrosde](https://github.com/openrosde)     |
| `profile/assets/`                  | Logo of OpenRoSDE, and the silhouettes of the robots and devices in `robots/`     |
| `AGENTS.md`                        | Rules of this repository, with the conventions that every repository shares       |
| `CODE_OF_CONDUCT.md`               | Code of conduct, adapted from the Contributor Covenant 2.1                        |
| `CONTRIBUTING.md`                  | Default contributing guide, with the workflow that every repository shares        |
| `SECURITY.md`                      | Security policy: how to report a vulnerability privately                          |
| `SUPPORT.md`                       | Where to find help                                                                |
| `.github/ISSUE_TEMPLATE/`          | Default issue description, with its contact links                                 |
| `.github/MILESTONE_TEMPLATE.md`    | Description of a milestone, which GitHub offers in no form                        |
| `.github/pull_request_template.md` | Default pull request description                                                  |

## 🎨 Robot Silhouettes

`profile/assets/robots/` holds one silhouette per platform and per device, named as its repository without `openrosde-platform-` or `openrosde-device-`, such as `ur5e.svg`.
Every README, guide, and page of OpenRoSDE shows these files, and [https://github.com/openrosde/openrosde-docs](https://github.com/openrosde/openrosde-docs) keeps a copy for the website.

- Draw a new silhouette by hand from simple shapes, and never trace or copy a picture, a drawing, or a mesh of the maker.
- Keep the canvas of 256 by 256 with the ground at 228, the three gradients of the logo, `back`, `front`, and `over`, and `#2B2C6B` for a lens or a slot.
- Leave out the logo and the name of the maker, and check the silhouette on a light and on a dark background, down to a width of 40 pixels.

## ⚖️ License

The files of this repository are licensed under the [Apache License 2.0](LICENSE), apart from `CODE_OF_CONDUCT.md`, which keeps the terms of the Contributor Covenant, as [`NOTICE`](NOTICE) records.
Copyright 2019 Coarobo GK.
