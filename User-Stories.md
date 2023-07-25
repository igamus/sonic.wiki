# User Stories

## Users

### Sign up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form and redirect me to my user, splash-page channel (`/channels/@me`).
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form and redirect me to my user, splash-page channel (`/channels/@me`).
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the `/home` page.
      * So that I can easily log out to keep my information secure.

## Servers

### Creating a Server

* As a logged in user, I can create a server
  * On the `/new-server` page:
    * I would like to enter the server name, a description, a server image, a banner image into a form and decide whether the server is public or private
      * After my server is successfully created, redirect to the server's general channel
      * If unsuccessful, I would like the site to inform me of failed validations without deleting my input data (so that I can try again)

### Viewing Servers

* As a logged-in user, I can browse 
    * random servers to join on the `/servers` page
    * servers I have joined on my sidebar
    * a description of a server on its `/server/:id` page
    * a server I have joined with all of its channels loaded so that I can post dank memes or something, I don't know and a button to leave it

### Updating Servers

* As a logged-in owner of a server, I can create, update, delete the server's channels
* As a logged-in owner of a server, I can update the server's information (name, description, image) or delete it from a form
    * If successfully updated, I am redirected to the server and can see my changes
    * If unsuccessful, I see validation errors in my form with my entered data still loaded

### Deleting Servers

* As a logged-in owner of a server, I can delete my server
    * Before deleting, I would like a modal asking me to confirm, forcing me to type in the server name to verify
    * If confirmed, my server is deleted, and I am redirected to my main splash page (`/channels/@me`) where my server no longer exists on my sidebar or list of servers
    * If cancelled, the modal disappears, and my server is safe

## Channels

### Create Channels
	* As a logged in owner of a server, I see an add channel button on the channel list.
		* Clicking the button opens a modal for channel name, submit, and cancel.
		
### View Channels
	* As a logged in user, I want to be able to view a list of the channels I have access to on my currently selected server.

### Update Channels
	* As a logged in owner of a server, I see a settings icon when hovering a channel of a server I own.
	* Clicking the settings icon opens a modal to change the name of the channel or delete it.

### Delete Channels
	* Clicking the Delete button in a channel settings brings up a confirm dialog.
		* Confirming the deletion removes the channel and returns to the general channel on that server.

## Messages

### Creating Messages

* As a logged-in user, I can send messages on channels I have joined
* My messages appear immediately on other pages after I send them without other users needing to refresh

### Reading Messages

* As a logged-in user, I can read messages on channels I have joined
* New messages from other users appear immediately without refreshing the page

### Deleting Messages

* As a logged-in user, I can delete messages I have sent
    * When I choose to delete a message, a modal prompts me, asking me if I am sure
    * If I confirm, the message deletes
    * If I cancel, the modal disappears and my message remains

## Reactions

### View Reactions
* As a logged-in user, I can view reactions on a message.
 * While viewing a message in a channel 
    * I can see the list of reactions, each displaying the emoji and the count of users who have reacted with that emoji.
    * Reactions are displayed in a visually clear and distinguishable way, making it easy to identify which emojis were used as reactions.

### Create Reactions
* As a logged-in user, I can create reactions to messages.
 * While viewing a message in a channel
    * I can click on the "Add Reaction" button located near the message.
    * Upon clicking, a modal or popover with a selection of emojis is shown to me.
    * I can pick an emoji from the list, and upon selection, my reaction is added to the message, increasing the reaction count.
    * If another user has already reacted with an emoji, selecting the same emoji again will increase the count of that specific reaction on the message.

### Deleting Reactions
* As a logged-in user, I can delete my reactions to messages.
 * While viewing a message in a channel:
     * If I have reacted to the message with one or more emojis, I can click on the "Remove Reaction" option for each reaction.
     * Upon removal, the reaction count for that specific emoji on the message decreases by one.
     * If I remove all my reactions for a specific message, the reaction section might disappear from the message display.