The component library release process is pretty much handled entirely by Fastlane.

Some things which need to be done *before* releasing are:
 - Updated the `CHANGELOG.md` under the `[Unreleased]` section with your changes
 - Have previously had your changes peer-reviewed and merged into master.

After the above have been done, checkout `master` and run the following command:
`fastlane take_release`

This lane makes sure that you are on `master` and have no uncommited changes on your branch, if either of those things are missing (or if you haven't updated the CHANGELOG file) the command will fail.

The lane will ask how you wish to update the version of the package (major, minor, patch) based on the last git tag that has been pushed.

After that it will take of everything else for you including the following:
 - Making sure the Swift Package is valid and up to date
 - Stamping the release in the changelog
 - Creating a release branch
 - Tagging the release commit 
 - Creating a Github release
 - Updating the version in the companion app
 - Creating a release PR to be merged back into master (Please note this step may hang - if so it *can* be cancelled and done manually without undoing any of the previous steps)
 - Starting the release pipeline on Bitrise via an API call. See [release.sh](https://github.com/hmrc/ios-components/blob/master/release.sh)
 - A Bitrise personal access token is needed in your shell path, saved under the name `BITRISE_TOKEN`. See [Bitrise docs](https://devcenter.bitrise.io/api/authentication).
After the PR has been released the release branch can be deleted
 - Two environment variables, `IOS_COMPONENTS_APP_SLUG` & `IOS_COMPONENTS_RELEASE_WORKFLOW_ID` will also need to be included in your bash/ZSH profile. Speak with [Chris](https://github.com/chrisob55) to obtain these values.
