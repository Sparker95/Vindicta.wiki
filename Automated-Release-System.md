# What?
This is how we can make releases to the development test server, and the Steam Workshop, from GitHub itself.

# How?
Using [GitHub Actions](https://github.com/features/actions) triggered by normal GitHub events.

## Deploying to the Development Server
To do this just accept a PR to the `development` branch (or commit to it, but you should prefer PRs).
The GitHub action [Build Dev](https://github.com/Sparker95/Vindicta/actions?query=workflow%3A%22Build+Dev%22) will run automatically, making a new build and pushing the mission pbos to the Development Server.

## Deploying to Steam Workshop
To do this you should PRs to push your changes from `development` to `master` branch.  
Once you are happy with the changes in `master` you should publish the pending [draft release](https://github.com/Sparker95/Vindicta/releases).  
Before this you should confirm the version number and changelog are appropriate; you can edit them freely. The version number should have been automatically incremented to have a minor version 1 greater than the previous release. This is normally correct, only very occasionally will we increase the major version number.  
When you are happy with the changelog and version number you should publish the release (marking it prerelease if we are still in alpha).  
This will trigger the publishing to Steam Workshop automatically using the latest version in `master` and the changelog from the release. It will also attach the latest build to the release itself.
