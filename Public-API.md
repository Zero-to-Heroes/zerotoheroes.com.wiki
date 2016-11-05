The API works around a few simple principles:

* No authentication needed - you won't handle Zero to Heroes credentials
* You need a key that is unique to your application, and to be able to generate a token that is unique for a given user. The applicationkey/usertoken pair will be used later on to link a Zero to Heroes site user to the credentials pair.

*Note: I've deprecated and removed from the doc the old APIs that required user authentication. Contact me [on Discord](https://discord.gg/uEh9gvJ) if you want to do some stuff the current API doesn't let you*

#Game / draft upload

The general flow is:

* The application needs to have a unique key to identify itself and avoid naming collision with another app
* The application needs to generate a unique token for each of its users. This identifier will act as the link between the uploaded files and the Zero to Heroes account
* Once a draft or game has been done in HS, the application can upload it, either uncompressed or gzipped using

		curl -v -F data=@"path_to_file" http://www.zerotoheroes.com/api/hearthstone/upload/[draft|game]/<application_key>/<user_token>

	For instance, `curl -v -F data=@"F:\Data\Hearthstone\output_log.gz" http://www.zerotoheroes.com/api/hearthstone/upload/game/sebApplicationKey/sebUniqueToken`

    * Drafts don't have a common standard format, so please contact me [on Discord](https://discord.gg/uEh9gvJ) to discuss.
    * Games can be uploaded from the Power.log file (it can contain several games which will be split and linked to different reviews) or from an HSReplay XML file
* You get a list of ids containing the ID of the review(s) that has been uploaded. This ID enables the application to display a link to the review, in the form `http://www.zerotoheroes.com/r/hearthstone/<review_id>`.
* Once the user clicks on the link and arrives on the page (and is logged on Zero to Heroes), a "Claim this account" button is shown. Upon clicking the button, all reviews created (previously and in the future) with the same application_key/user_token are (and will be) associated with that user account
* There is no restriction to the number of accounts a user can be associated with

##Alternative 2-steps flow for games

An additional endpoint exists to create an empty shell for the review to be able to construct the URL without waiting for the upload to complete. This is used by the Zero to Heroes HDT plugin for instance to display the "Review your game" popup as soon as the game ends. By the time the user clicks on it and goes to the page, the full game is usually already uploaded and parsed.

To use this, the flow changes slightly:

* First do a POST call to `curl -v -X POST http://www.zerotoheroes.com/api/hearthstone/upload/game/init` and you'll receive an ID
* Then send the data to `curl -v -F data=@"path_to_file" http://www.zerotoheroes.com/api/hearthstone/upload/game/<reviewId>/<application_key>/<user_token>`

This flow only works if your log file (either power.log or xml replay) contains a single game. If there is a need to support multiple game uploads using this flow, please let me know.