Welcome to the Jetpack Beta wiki!

Download the latest and greatest version of [Jetpack Beta here](https://github.com/Automattic/jetpack-beta/releases/latest) and choose the `jetpack-beta.zip` asset. 

Please report issues in the [Jetpack issue tracker](https://github.com/Automattic/jetpack/issues/new/choose). 

Do sign up for the [beta program](https://jetpack.com/beta/).
Do report issue about [Jetpack!](https://github.com/Automattic/jetpack/issues/new)

## Releasing a new version of Jetpack Beta 
- Release a new version of Jetpack Beta via the Monorepo's usual process.
- Tag a new version in this repo in the `x.y.z` format. (The older `v1.0.0` format is legacy for pre-3.0 versions. No longer needed, though super old sites running 2.x versions need to manually update).
- Download the source ZIP for the tag. (On OS X, it'll unzip into a folder of `jetpack-beta-3.0.3`)
- Rename that directory to `jetpack-beta` and then run `zip -r jetpack-beta.php jetpack-beta/` via Terminal sitting on the directory that has `jetpack-beta` within it.
- Create a GitHub release of that tag and upload it as an asset to the GitHub Release.
- This will trigger an autoupdate for all the Sites that have autoupdates enabled. 

## How Jetpack beta works. 
- We keep the beta manage version of Jetpack in a folder called jetpack-dev. 
- The folder gets removed when the Jetpack beta plugin gets deactivated.

### How Autoupdates work.
- Autoupdates work by having the wp-cron.php run Jetpack_Beta::run_autoupdate(); every hour. 
- Which updates both the Jetpack and Jetpack Beta plugin if the site admin so chooses.
- Since version 2.1.0 we send an email to the admin email about the autoupdate. To not send the email you can set the constant. `define( 'JETPACK_BETA_SKIP_EMAIL', true);` 
- Note this is different from how Jetpack autoupdates work. 
The reason for that is we didn't want Jetpack to have to be connected for autoupdates to Jetpack Beta to work. 










