My first public API, so don't hesitate to provide feedback to help me improve it.

The idea is to open at least some features of the site to allow integration with trackers.  
Ultimately, I'd like to use the same API for the in-site UI, but it's too messy for now, as it was developed with a "I just need to make it work" mindset to be as quick as possible.

Also, the site itself is closed-source for now, though I'd like to open it in the future (see the [Home page](Home) for more ramblings on that)

#User authentication

##Register

Most calls need to be authenticated for now, since we want to use ZetoH as the repository to store users' games. Anonymous upload may be developed in the future depending on the demand 

	curl -H "Content-Type: application/json" -X POST -d "{ \"username\": \"curluser\", \"password\": \"curluser\", \"email\": \"curluser@curl.com\", \"registerlocation\": \"hstracker\" }" http://www.zerotoheroes.com/api/users

username is the display name and what you'll use to login  
email is for now used only for password recovery and as a possible identifier to login  
registerLocation is optional and used only for stats purposes. It's basically an identifier of the request origin



##Login

For now a login call is required to get an X-Auth-Token, even after a successful registration. This will change in the future (and the register action will return the token directly), but for now you need two calls

	curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"Seb\",\"password\":\"test\"}" http://www.zerotoheroes.com/api/login

#Upload game logs

##Upload log file

*Needs to be authenticated*

Authentication is done by passing the X-Auth-Token in the request header returned by the Login endpoint. Expiration is long (several weeks), but in case you get 404 NOT FOUND error, just re-login (by the way I'm not sure 404 is the correct error message).  
In case the token isn't present, you'll get a 403 FORBIDDEN error

	curl -H "X-Auth-Token: <your_token>" -F data=@"path_to_file" http://www.zerotoheroes.com/api/hearthstone/upload/review

(you can upload a gzipped file by targeting the /upload/review/gzip endpoint instead)

It returns a list of IDs, that correspond to the proto-reviews that have been created. When uploading a full Power.log file you can have several games, and reviews are returned in chronological order.  
I'm not sure it's really usable in case of several games, so probably some work to do here. Should be ok with 1 file = 1 game.

Once a review is created, it's not published yet


##Update review details

*Needs to be authenticated*

A few fields can be updated:

* title - a string summing up what the game is about
* text (though probably better to update this one directly on the site) - a string that explains what the user expects from the reviewers, his thought process, the plays he's unsure about, etc
* tags - a JSON array containing tags that caracterize the game further. There are two types of tags:
	* the deck archetypes (see [the full list])
	* other meta data tags
    	* "Entertainment" if the user just want to show off their game and isn't looking for feedback
    	* Probably an "Automated Upload" tag to indicate the game was uploaded by a tool and has not been really reviewed by the user yet. To be discussed
    * a tag is a JSON object containing the "text" property (cf example below)
* participantDetails - a JSON object giving basic information about the players and the game level. The structure is 
		{
			"playerName": "name of the player uploading the game",
			"playerCategory": "the class, in english and lowercase",
			"opponentName": "same",
			"opponentCategory": "same",
			"skillLevel": "indication of the game level, from [this list]"
		}
* visibility: "private", "restricted" or "public"
	* private is only visibly by the person who uploaded the game
	* restricted is visible by anyone with the link
	* public is visible by anyone and is returned by on-site searches

Please note that at this stage, the review is still not visible. It needs to be published first

	curl -H "Content-Type: application/json" -H "X-Auth-Token: <your_token>" -X PUT -d "{\"title\":\"First review from cURL\", \"participantDetails\": { \"playerName\": \"Daedin\", \"opponentName\": \"cerberefury\", \"playerCategory\": \"warlock\", \"opponentCategory\": \"warrior\", \"skillLevel\": [ { \"text\": \"Arena 7-8 wins\" } ] }, \"tags\": [ { \"text\": \"Control Warrior\" } ]}" http://www.zerotoheroes.com/api/hearthstone/review/<review_id>



##Publish review

Makes a review part of the site. Mandatory step if you want anyone (including the author) to be able to search for the review

	curl -H "X-Auth-Token: <your_token>" -X POST http://www.zerotoheroes.com/api/hearthstone/review/<review_id>/publish


##Get review 

Processing of the replay file is done asynchronously. Once the file is processed, the "transcodingDone" field is set to "true" on the review.  
Can be useful to avoid sending a link to the user to see their review before it is actually viewable.  
Getting a review also gives you the URL at which the review can be consulted, in review.url

	curl -H "X-Auth-Token: <your_token>" http://www.zerotoheroes.com/api/hearthstone/review/<review_id>

Specifying the X-Auth-Token is only necessary for private reviews (private is the default visibility if not otherwise specified)

#Upload draft

*Needs to be authenticated*

Authentication is done by passing the X-Auth-Token in the request header returned by the Login endpoint. Expiration is long (several weeks), but in case you get 404 NOT FOUND error, just re-login (by the way I'm not sure 404 is the correct error message).  
In case the token isn't present, you'll get a 403 FORBIDDEN error

	curl -H "X-Auth-Token: <your_token>" -F data=@"path_to_file" http://www.zerotoheroes.com/api/hearthstone/upload/draft

(no gzip endpoint provided for now, as draft files are really small, just let me know if you'd like one)

It returns a list of IDs, that contains the single ID of the review that has been created.

#Proof of Concept - anonymous flow with application account (not live yet)

This will probably be the default flow once it's proven and working, as it's pretty convenient. It doesn't require the application to handle any credentials linked to Zero to Heroes. The general flow is:

* The application needs to have a unique key to identify itself and avoid naming collision with another app
* The application needs to generate a unique token for each of its users. This identifier will act as the link between the uploaded files and the Zero to Heroes account
* Once a draft (or game later on, for now only draft has been implemented) has been done, the application can upload it using

		curl -v -F data=@"path_to_file" http://www.zerotoheroes.com/api/hearthstone/upload/draft/<application_key>/<user_token>

* You get a list of ids containing a single ID of the draft that has been uploaded. This ID enables the application to display a link to the review, in the form `http://www.zerotoheroes.com/r/hearthstone/<review_id>`
* Once the user clicks on the link and arrives on the page (and is logged on Zero to Heroes), a "Claim this account" button is shown. Upon clicking the button, all reviews created (previously and in the future) with the same application_key/user_token are (and will be) associated with that user account
* There is no restriction to the number of accounts a user can be associated with

#Proof of Concept - anonymous flow with UI integration

If you don't want to store or handle ZetoH credentials, you can keep the flow fully anonymous:

1. Upload a log file `curl -v -F data=@"path_to_game_log_file" http://www.zerotoheroes.com/api/hearthstone/upload/review` (or /upload/review/gzip if the file is gzipped)
2. You get a list of ids, one for each game in the log file (order is preserved). For each review you're interested in, you can then get the full review with `curl -v http://www.zerotoheroes.com/api/hearthstone/review/<review_id>`. You can then get the "key" property that reference the id of the replay file on my storage system
3. Then open a browser to `http://www.zerotoheroes.com/s/hearthstone/upload/replay/review?key=<the_key>&id=<the_review_id>`. This will take the user to the last stage of the upload flow, with the review already pre-populated. He can then decide to publish it, like in a normal manual way.

This is just a proof of concept, there are still things to do around security mainly, but I just wanted to know if this could be useful.