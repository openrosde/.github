---
name: Task
about: Report a problem, or plan a piece of work, with its context, its tasks, and its outcome.
---

<!--
Title the issue with a plain descriptive sentence, such as `Gripper does not respond on UR5e realworld bringup`, and never in the format of a commit.
Report a problem of a platform or a device in its own repository, and a security vulnerability privately, as https://github.com/openrosde/.github/blob/main/SECURITY.md describes.
Keep the sections that apply, delete the others, and delete every comment before saving.
-->

## 🧭 Context

<!--
Say why the work is needed, so that a person or an agent understands it from this issue alone, without a chat or an earlier session.
Describe the request, the observation, or the problem, and for a problem give the steps that show it, what happens, and what should happen.
For a problem, also give the setup of `OPENROSDE_ROBOT_SETUP`, whether it shows in simulation or on a real robot, the operating system of the host, the version from `git describe --tags --always`, and the output of the command, with every password and token removed.
Example: The session of `turtlebot3-ros2` opens without its tab `tools`, so nobody can start the FlexBE WebUI from it.
Example: To see it, run `bash ./SWITCH-ROBOT-SETUP.bash turtlebot3-ros2`, then `bash ./RUN-TMUX-SESSION.bash`.
-->

## 🚦 Decisions

<!--
List the questions that someone has to answer before the work can end, one checkbox per question, with the recommended answer first.
Check a box once its question is answered, and write the answer on the same line.
Example: - [ ] Does the session warn about a pane file with an unknown window (recommended), or stop?
Example: - [x] Does the fix also cover ROS 1? Yes, since both read the same pane files.
-->

## 📋 Tasks

<!--
List what to do, one checkbox per task, each one opening with a verb, in the order of the work, so that a person or an agent can take them one by one.
Example: - [ ] Read the window `tools` of the pane file of the platform.
Example: - [ ] Add a test with a pane file that holds this window.
-->

## 🎯 Outcome

<!--
Describe what is true once the issue is closed, in a way that a person or an agent can check.
Example: The session opens its tab `tools` on every platform, and the new test passes.
-->

## 🔗 Related

<!--
List the issues, the pull requests, and the pages that this issue depends on or continues, one per line.
Example: Refs #12
Example: https://github.com/openrosde/openrosde/blob/dev/docs/advanced-usage.md
-->
