# Repository setup and release

Use one team repository. The local prototype was developed in the following stacked branches.

| Branch | Review focus |
| --- | --- |
| `feature/booking-api` | Shared models, endpoint contract, time rules, and unit tests |
| `feature/booking-storage` | H2 schema, room locks, HTTP tests, and benchmark |
| `feature/client-delivery` | CLI, Gradle quality gate, and tag-triggered release |

To publish the prototype, push the baseline `main` and the complete `feature/client-delivery` branch. It contains the workflow and all three increments. Open an integration pull request to `main`. Once GitHub has run the workflow and exposes the check, protect `main` by requiring a pull request, at least one approving review, and the **Gradle quality gate** before merging. Team members then use their own branches and PRs for follow-up work. Configure the project board with the team's tasks, actual owners, and progress. Use the project record for decisions, evidence links, and weekly updates.

Every push and pull request runs a clean Gradle build. A tag in the form `vMAJOR.MINOR.PATCH` starts the same checks and packages the server JAR and CLI ZIP. The release job checks that the tagged commit belongs to `main`'s history and publishes the files with generated notes. Add the tag after the target commit passes review.

For the course demonstration, start with a reviewed change, such as an update to the fictional room descriptions. Show the commit, the passing checks, and the GitHub Release for the tagged version. Run the packaged server and client, then demonstrate a successful booking, an overlapping request, and a cancellation. Record the actual commit, workflow run, release, and test evidence in the final report.

## Verify the published Windows packages

Download the server JAR and CLI ZIP from [release v0.1.0](https://github.com/yangziyi0528/team-campus-study-room-booking/releases/tag/v0.1.0) for commit `1d172b2`. From the download directory, calculate the hashes and compare them with the release page.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\study-room-server.jar', '.\study-room-cli.zip'
~~~

| File | Verified SHA-256 |
| --- | --- |
| `study-room-server.jar` | `fbc4f19164769c2f99bd1e12cb5b5cc44053442e5d802e4f65f78e605c982f13` |
| `study-room-cli.zip` | `d8dcf17d59e2b72f4ec695bc9d5b6ce5cd87ab160d416698c4e1b107162dc7c3` |

In a dedicated working directory containing the JAR, run `java -jar study-room-server.jar`. Extract the ZIP, then use `study-room.bat` from its `bin` directory to list rooms, check availability, book, view history, and cancel. An overlapping request returns HTTP 409 with CLI exit code 3. Invalid input returns exit code 2. After stopping the server, the client returns exit code 1 and prints a connection error. The [release verification](https://github.com/yangziyi0528/team-campus-study-room-booking/issues/5#issuecomment-7300546993) records all 11 passing checks.
