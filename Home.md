Welcome to the Jetpack Beta wiki!

Download the latest and greatest version of [Jetpack Beta here](https://github.com/Automattic/jetpack-beta/archive/master.zip). 

Please report issues in the [repo's issue tracker](https://github.com/Automattic/jetpack-beta/issues/new). 

Do sign up for the [beta program](https://jetpack.com/beta/).
Do report issue about [Jetpack here](https://github.com/Automattic/jetpack/issues/new)

## Releasing a new version of Jetpack Beta 
- [Create a release tag](https://github.com/Automattic/jetpack-beta/releases/new) from the `master` branch. 
- Make sure the the Jetpack Beta version is unique. See https://github.com/Automattic/jetpack-beta/blob/master/jetpack-beta.php#L6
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










