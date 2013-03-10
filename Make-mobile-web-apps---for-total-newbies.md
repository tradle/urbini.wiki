## Inception
You have an idea for a new Facebook, you see the mobile app economy creating 500K jobs and becoming a $30B industry with a 60% yearly growth, you feel your inner Zuck rising, but you gulp up another Prozac and do, well ... nothing great. Despair not. I will show you how to use a breakthrough new system called Urbien to create a professional mobile app using just the browser, and .. launch it for free, you heard it. All you need to learn is how to make models. Models are a hackerspeak for common concepts, like people, products, places, businesses, orders. In this course you will learn how to formally describe 'an Order for a Product placed to a Business by a Person at a Place' which makes for a full featured e-commerce app, built in 20 lines.

## Making... scratch that, _faking_ your first mobile app

Making an app is hard. Making a meaningful mobile apps is insanely hard, even for a professional developer. But you lucked out. Get off that lazy bench, and go do your exercises. Soon, oh so very soon, you will see your app on iPhone or an Android phone. 

### Fork existing app

Forking is a hackerspeak of making a copy of the code, written by someone else. A site http://github.com popularized this term. After you make a copy, you can make any changes without being yelled at. Experiment, fail, start anew by making another copy, and this is how you learn. If you feel good about your improvements, you can offer the original author to incorporate them, by issuing a pull request. This is the essence of modern development, it happens in the open, it is iterative, and it allows people to learn from each other. Cool, hah? You want to be a hacker, then act as a hacker, fork it. 

1. go to http://urbien.com on your smartphone, or to http://urbien.com/app/UrbienApp in desktop browser, that is Firefox, Chrome or Safari. Did I hear someone utter Internet Explorer? Get out of this class, you know where the door is. Seriously, you are a hacker, act like one! What?! Not a hacker? Fake it till you make it!
2. Click app gallery. And click on any app you like as your starting point.
3. See 'fork me' in the top right corner? Click it.
4. You will be asked to login with your Facebook, Twitter, G+ or other social network Urbien supports. 

You now see in front of you your first app. Give it a good name fitting an accomplished person, you are about to become. Then describe it to your audience in simple practical terms. No fraking marketing talk, for frak's sake. Remember, you are a hacker, and we hate that sh*t.

### Examine your app
Each app has 3 key components: Models, Templates, Views.

1. Models. Remember, these are your main concepts, like orders, payments, etc. Each model has properties, like a Person has first name, last name, age, height. Now pay attention. First and last name are strings, age is integer and height is float (can contain integers with fractions). These are simple, that is why they are called primitive props. The more interesting props point to other models, forming links between Web resources. E.g. Person's property 'city of birth' points to River Edge, which is not a string, it is a City. City is a model and it has its own properties. Now give yourself a pat on the back, as you have just learned the coolest things that you will using a lot later. Props like 'city of birth', otherwise called the resource props, form the very fabric of the mobile Web. 
2. Templates. Templates are just small chunks of html. Sorry, gotta throw this heavy term on you. Wait.. you are from the 21st century, right? Then your mom must have dropped it on you, while you were sucking on her tit. What is cool about templates is that they work like your junk mail. Confess, you are never tired of opening mail starting with: "Oh our dearest Alexa Readthemall! We are so happy to sell you some new shit and for the price of 3 times the same shit". That part where you precious name is, was actually occupied by a so called variable which looked like this: "Oh our dearest {{dumbass-reading-this-junk}}! We are so ...". You get the point. Templates contain variables, so that you mobile developer can harass with this one template all million of your users, calling them names, their own names preferably.
3. Views. Hey, easy so far, right? So, I will not scare you with views. These are written in Javascript and control all visual aspects of your app. But you need to first get your JS 101 on codeacademy from another witty asshole like me to write them. Wait, do not go yet. Good news is you do not have to even know what views are, since Urbien team prepared all the views you need along with all templates you need, so you just need to really know and do one thing, the modeling. 

Repeat after me: Models, templates and views. Oops. Do it gain: Models, Models, Models. These 3 Ms are critical for your app to operate. yet for it to succeed the main ingredient is to establish connections to other apps. Having a phone is good, but it is a bit more useful if you can call someone, n'est-ce pas?

## App network

_Note: words that start with capital letters, such as Artist or Potato or Potato (alternate pronunciation), usually refer to models. Occasionally they refer to the beginning of a sentence._

Building an app from scratch has never been easier, but sometimes you can make something great by tying a bow on an already great thing. A toaster is great, but a toaster with a bowtie? Legendary. We call such apps "remixes."

### Remixes

Let's say someone (like me) made an app that organizes music into Albums, Artists and Tracks.
Now someone (like you) has an idea for an app that allows people to create and share Playlists and see which playlists are the most popular. 
* Maybe this app will help people scope out brilliant DJs. 
* Maybe this app will be a variant of a shopping cart for music, and users will be able to buy a Playlist of songs as opposed to an Album.
* Maybe this app will help people discover new artists by tagging on 1 additional (free) track from a new artist for every playlist you make.

You could, of course, have me assassinated and forge my will to bequeath my Music app unto you. I'd say that these days, that's pretty much your only viable option.

Or...you could simply plug your app into mine. Help yourself, I don't mind the extra traffic you'll bring me. 

Your first-cut Playlist model could simply be a list of Tracks from my app. All the functionality of Tracks, Artists and Albums will still be present in your app, courtesy of my app. When I add functionality to my app, your app will gain that functionality immediately.

Your first remix app may only take you a few minutes to make. The key is to find the right bowtie, and that's up to you as an artist, not a programmer.

Remixes are great, but your juices can't be contained in such a small vessel, so on to Reactors.

### Reactors

Toasters are awesome, but how cool would it be if every time your toast popped out, your taxes did themselves?

Let's say someone (like me) made an app that helps people keep track of their fitness. I let people track Runs, Weightlifting, Extreme Typing, etc.

Now someone (like you) has an idea for an app that monitors a person's calorie intake and expendature. You (rightly) think that no one wants to enter the same data 10 times into 10 apps. It's really fun but it's really not. When they enter a Run in the Fitness app, they probably don't want to go to their "To Calories or Not to Calories" app (you should really reconsider that title btw), and enter that Run in again.

You already had me assassinated twice but my Fitness app just doesn't know when to give up, so...
You simply plug your app into mine. You make a little Trigger, that listens to when a person makes a Run or a Weightlift or an Exteme Typing entry, and converts it to a Calorie, via high tech known to the hacker elite as "copy and paste."

Encouraged by your success, you write another little Trigger, that listens to when a person makes a Meal, Snack or a Binge entry in the Foodie app, and convert those to Calorie entries too.

Now if someone has all of our apps installed, they never need to enter anything twice. They'll enter their Runs and their Snacks and your app will do all the work for them and they'll be eternally grateful...for approximately five seconds, and then take your awesomeness for granted.