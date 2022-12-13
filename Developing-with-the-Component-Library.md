# WARNING - OUT OF DATE - DO NOT USE THESE SCRIPTS - INSTEAD DRAG SPM LIB INTO COMPANION PROJECT IN SAME MANNER AS https://github.com/hmrc/ios-app/wiki/Swift-Package-Manager-Development

We've added some helper lanes within Fastlane to streamline the development process with this library.

## Helper Lanes
- `sync_project_with_local_components`
  - This should be run at the start of your development process, it will set the Swift Package URL in the project set within `LOCAL_PROJECT_PATH` to the local version of this repo and save a copy of the current remote tag within `TAG_FILE`

- `update_dependent_projects` 
  - Run this when you wish to see changes made within the Component Library reflected within your project. This will commit any outstanding changes under a development message, create a development tag (using current date time to prevent conflicts) and set the Swift Package Manifest of your project to that tag.

  NOTE: Before Xcode 12.4 some work needs to be done inside Xcode to actually get your project to point at this new tag however, within the Swift Package Manager view within your project, double click the component library package to bring up the package rules. Just click done and it should bring up a dialogue asking to read from disk. Just tap read from disk and it should resolve the new component version.

- `reset_dependent_projects` 
  - Resets your project back to the remote URL and tag of the remote component library. It will also remove all the development tags created from your local repo, and remove the `TAG_FILE`. We recommend doing an interactive rebase to clear the commit history of the development commits to keep a clean git history.

### Developing with the companion application
If you're developing the component library whilst using the companion app you *will* still need to use the above lanes.
The only difference (to save constantly changing your `.env` file) is to append `update_companion:true` as the lanes now where the companion app is as it's all in the same repo.

The lanes then become:
- `sync_project_with_local_components update_companion:true`
- `update_dependent_projects update_companion:true` 
- `reset_dependent_projects update_companion:true` 

## Environment Variables
For these we recommend adding a `.env` file to into the Fastlane directory with the following variables added: 
- TAG_FILE 
  - The file created by the helper lanes to keep track of development tags. This can be called anything you like; however we recommend `.tag_values` as this has already been added to `.gitignore`
- LOCAL_PROJECT_PATH
  - An absolute path to your local project which uses the Component Library
- REMOTE_COMPONENTS_URL = `https://github.com/hmrc/ios-components.git`

Example `.env` file:
```
LOCAL_PROJECT_PATH = /Users/{your_user}/{path-to-project}/{project_name}.xcodeproj
REMOTE_COMPONENTS_URL = https://github.com/hmrc/ios-components.git
TAG_FILE = .tag_values
```