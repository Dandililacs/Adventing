# Custom Present Box!!
You've spent the past few days making a ton of cool projects, celebrating the holiday spirit with the community, and (probably) worrying a bit about what the perfect gift to get your loved ones would be, but... *what if the present box itself could be a special part of your gift?*

![](https://cdn.hackclub.com/01a2a114-f7e4-7dfa-b953-24297778754a/DAY9FINALIMG2.png)

That's right! We're making 2 custom-engraved gift boxes that you can put presents inside and give to your amazing loved ones!!

Today you'll learn how to debug errors, make several parts and put them together in assembly, scale features with the transform feature in OnShape, and use the text tool in onshape to make really cool custom engravings!

(**Note:** You can use a different CAD Program like Fusion or FreeCAD instead, but this guide is made specifically for OnShape and the advent team has more experience with OnShape, so if you are new to CAD and may need help, I would *very strongly* recommend you using Onshape.)

# Video Guide (Optional)
Hi there real quick!! If you get stuck on a certain area and want to better see what I've done in Onshape, check out this video version of the guide I made here! 

<video src="https://youtu.be/FO8rUdpRNDg" width="500" controls></video>

Parts of the video are separated in the same way as the guide to make skipping easier if you're coming to it from the written guide!

# Errors and Debugging Tips (Optional)
No matter where you are in your CAD experience, you're going to run into an error in OnShape where something just... won't work, and it can be genuinely frustrating if you don't know what to do, so I'm going to walk you through how I would personally go about identifying and fixing errors!

> * This is the longest section of this guide. Although this portion of the guide isn't mandatory to read and you could just skip ahead, I personally think it's super useful and would love for you to reference it if you run into any errors!
>

### The red text
Ususally when you run into an error in OnShape, there's going to be red text. This is really important to take notice of and read since it tells you both where and what the error is. Take note of this and hover over any red text in the sidebar to see why the error occured. It should look something like this in your sidebar.

| Error Location | Error Reasoning |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a097-e0bb-7d51-b046-70933c46f2a7/DAY9ERRORS1.png) |![](https://cdn.hackclub.com/01a2a097-e1bb-7c20-865f-05ed9cb93d16/DAY9ERRORS2.png) |


### 1. Check if it's a fluke 
Now, I'm going to be honest, sometimes these errors show up when they theoretically shouldn't or it's just because of a typo, so before doing anything else, just undo your last step before the error and try re-doing those steps to see if it was a fluke first!

### 2. Error Decoding
If the error still persists, take a closer look at the explanation you're given when you get that red text. It can let you know exactly what's going on, and if you're not sure what it meant, you can just copy the error text and look up what it means in a search engine or help forum!

### 3. Numbers
Sometimes changing your numbers to be a little higher or lower can fix an error, like in this example where making the thickness in one part lower can fix it! So long as it doesn't impact the actual functionality of your build and you aren't trying to make something super precise, it's usually alright to tweak numbers that you used in your last step a bit so they'll work!

### 4. The video
For this specific guide, I've attatched a video of this whole process I used to build this in the previous tab. This can be really handy to see if you took a wrong step somewhere or just want to see exactly where everything is!


### 5. Asking for help
If none of these work for you or you want extra help, we have help for you in [#advent-support](https://hackclub.enterprise.slack.com/archives/C0CTHR383MF), but how you ask for help can be key to how fast and effectively you recieve it.

1. If you want a fast and efficient response to a CAD error, please first go through the debugging steps above to make sure that these don't fix it. These 4 steps above genuinely solve like 95% of all CAD errors I've gotten questions about, and even if it doesn't fix yours, can give me a lot of info on what could be going on in your build!

2. When you're asking for support in debugging errors, please be specific in what's happening. Note which step you're on and include either a screenshot or screen reccording that shows your current build, the red text, and the error explanation text, and what you have set-up for your current step so the team can see exactly what's happening! 

Here's a really good example of a message that makes it a lot easier for us to help out quickly!

> I was trying to make a lip for this cookie cutter, but this error kept popping up when I tried to extrude it, and I can't get it to work unless the thickness is like 0.0001 inches
![](https://cdn.hackclub.com/01a2a09f-8f75-7a9a-b7f0-d0b616e68828/ErrorsExample.png)
>

With that all said, good luck with your project, and I'm always happy to help you if you run into any issues!!

# Making the Document
First, log in to or sign up for my favorite free and online CAD software [Onshape](https://www.onshape.com$0)!

Once you're signed in, you should be at your home dashboard that looks something like this!

![](https://cdn.hackclub.com/01a2a09d-b897-7d94-876e-20533fb2b698/OnshapeDashboard.png)

Click the blue "Create Document" button and then name your document something relevent like "PresentBoxes"
|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a097-deaa-7c7f-8060-2625ac9259af/DAY9DOCUMENT1.png) |![](https://cdn.hackclub.com/01a2a097-df63-761b-8e5d-fb1c5a673d4d/DAY9DOCUMENT2.png) |

Now go into workplace units and change it to inches because I'm from the United States and that's what I use here for my units. This just makes sure that all of our units are going to be the same throughout the build!

|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a097-e007-7fd7-a278-2bc748281dd4/DAY9DOCUMENT3.png)|![](https://cdn.hackclub.com/01a2a0a3-e6ca-7156-bfd2-0ab6f8ea3464/ForgotThis.png) |

# Time Tracking
*Taken from  [@javi](https://hackclub.enterprise.slack.com/team/U0BBF2VMG5R)'s Day 1 guide!!!*

Before we continue, we need to set up our time tracking! You can't submit a project without it, so we'll be using [Lapse](https://lapse.hackclub.com/) to track time spent making your boxes. If you haven't used Lapse before, it only takes a couple clicks to set up so don't worry!
 
First, head to [lapse.hackclub.com](https://lapse.hackclub.com/) and sign in with Hack Club. Then, follow the steps in the annotated screenshots below:
 
![](https://cdn.hackclub.com/01a2779f-5f66-7bc9-a471-7d565e8eb5be/Advent%20(30).png)
![](https://cdn.hackclub.com/01a2779f-5e47-7f48-ac19-76d6f7239110/Advent%20(31).png)
![](https://cdn.hackclub.com/01a2779f-6055-7e73-b28c-f97ccf7c3c99/Advent%20(32).png)
<img src="https://cdn.hackclub.com/01a2779f-5d7d-7eef-bfc1-58f027012ebb/Advent%20(33).png" width="300" style="margin: 0 auto">
 
And ta-da, you're all set up! Make sure to keep your Lapse tab open so it continues to record a timelapse of your screen as you work on your project. You can also pause or stop the recording at any time. 
 
When you're done with your project and stop the recording, you can "cut" parts during which you weren't working or "mask" parts where sensitive information might've been visible (if a notification from a friend popped up, for example). Once that's done, fill the details of your timelapse and sync it to Hackatime by selecting to make a new Hackatime project for the timelapse, like in the screenshot below!
 
<img src="https://cdn.hackclub.com/01a277b1-5ec3-793d-abd5-589032b7cbde/Advent%20(34).png" width="300" style="margin: 0 auto">
 
 
Now that we have our time tracking sorted, we should be good to actually start working on the boxes!!

# The Box Construction
Now that I have my document set up, I can build a box! Now let's imagine that I'm trying to give [this brick I have in my personal website](http://katce.me/BRICKONLAPTOP) to someone and need to make a box for it. I've measured the brick so far, and it looks like it should fit in a 4 x 8 x 2.5 inch box.

> Once I have my document open, I like to use the cube in the top right corner of my screen to change my perspective on the model. You can either click on the arrows around the box or on the box directly to shift the perspective of the build. I've clicked the "top" of the box for most my sketching here, but you may see other perspectives throughout the tutorial as I move the view cube!
>

## Sketching
❤️To get started, I'm going to start a "Sketch" (shift+s) in the OnShape and select the "top plane" to begin drawing my box.


🩷I'll select the rectangle drawing tool(g). 

💚Then click and drag to make a rectangle shape.

![](https://cdn.hackclub.com/01a2a097-da43-7d80-a786-c8e99e1ef7ee/DAY9BUILDIMAGE1.png)

I can then select the dimension tool(d). This tool lets me make sure that dimensions (like side length, angles, etc) are defined and stay the same as I add more stuff!

Once I have the dimension tool selected, I can click an edge of the rectangle, drag the measurment out, and then click on it again to change it for each line. In this case, I'm changing it to be 4 x 8 inches!

![](https://cdn.hackclub.com/01a2a097-db55-7d81-89e9-cc57cd064278/DAY9BUILDIMAGE2.png)

Click the green checkmark to confirm the sketch! 

## Making it 3D
❤️To make your rectangle 3D, select the Extrude tool(shift+e) and select your rectangle. 

🩷Then ensure that the extrude pop-up is on "Solid | New" and that your depth is the same as the height you want your box to be (2.5 inches in my case)! 

💚Finally, you can confirm your extrude with the green checkmark!

![](https://cdn.hackclub.com/01a2a097-dc4f-768c-8709-4c2108b8faa1/DAY9BUILDIMAGE3.png)

But now it just looks like a block, so it's time to hollow it out with the Shell tool!

Select the Shell tool, select the face closest to the top plane, and set the shell thickness to 0.1 inches.

![](https://cdn.hackclub.com/01a2a097-ddbf-7e17-9776-648f29c4fea1/DAY9BUILDIMAGE4.png)

Now you have the container for your box!
# The Lid
❤️For the lid, you're going to start a new sketch and place it on the "Face of Extrude 1," which should be the top of your box's walls!

🩷In the sketch, you will select the rectangle tool again and retrace the outline of the box. 

💚Then confirm the sketch.

![](https://cdn.hackclub.com/01a2a097-d77f-733b-bc82-5ee3ac61ff7d/BUILDIMAGE5.png)

Now extrude the lid to your desired height (Solid | New | 0.5 inches in my case) so you end with something like this and have 2 parts in your sidebar!

|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a097-d891-71c2-a455-84658e0faba1/BUILDIMAGE6.png)|![](https://cdn.hackclub.com/01a2a097-d989-7de4-a3e1-91a1991f4173/BUILDIMAGE7.png)|


> Optional: Rename the parts by left clicking them and selecting "rename." You can rename Part 1 "Container" and Part 2 "Lid" to help you keep things organized!
>
# The Sliding Mechanism

## The Trapezoids
Now that you've got your container that can actually hold your gift, it's important to make sure it can close properly and not have the lid just fall off, so we'll build a sliding mechanism!

Switch perspectives to view the front and start a new sketch.

❤️ On this sketch, select the front face of the container. This will read as "Face of Extrude 1"

🩷 Select the line tool(l)

💚 Draw out a trapazoid like the one drawn below (it doesn't have to be exact)! 

![](https://cdn.hackclub.com/01a2a097-e2d0-726c-b958-e9795f11f304/DAY9MECHIMAGE1.png)

Now we can dimension each part of the trapezoid to be exactly what we want! Select the dimension tool and set everything to the dimensions shown below.
![](https://cdn.hackclub.com/01a2a097-e3d0-72bb-b62b-61086e04bf96/DAY9MECHIMG2.png)

Now.. it's in a bit of a strange place for a sliding lid, so we're going to move it so that it will overlap with the lid! 

❤️ Select the coincident tool (i)

🩷 Click the bottom left corner of the trapezoid

💚 Click the upper left corner of the box

And just like magic, your trapezoid is in the right spot!
![](https://cdn.hackclub.com/01a2a097-e475-7dda-a3d6-b4ed50ffe5d3/DAY9MECHIMG3.png)


Now repeat that process but on the other side of that face so that you end up with this!

![](https://cdn.hackclub.com/01a2a097-e525-701d-a118-29fed56ee6d7/DAY9MECHIMG4.png)

Confirm the sketch!
## Extruding Mechanism
❤️ Now select extrude and set it to "Solid | Add." Select the two red trapezoids from our sketch.

🩷 Extrude the trapezoids to the length of the box minus 0.5 inches (7.5 inches here)!

💚 The extrude should ask you to choose a merge scope here. Click the container for this so that the trapezoids now become one with the container!

![](https://cdn.hackclub.com/01a2a097-e5d7-7693-8fb1-2c502e7000a2/DAY9MECHIMG5.png)
(Pretend the image says 7.5 inches instead of 8.5)

Now there are still gray patches all over the trapezoids. That's because the lid is still a whole rectangle and overlaps with the trapezoids! 

❤️ To make holes in the lid so the trapezoids can fit, we're going to select the extrude feature again but this time choose "Solid | Remove" on the two trapezoids.

🩷 Extrude the trapezoids to the same length (7.5 inches)

💚 Select the merge scope as the lid, so that the extrude removal becomes a part of the lid

![](https://cdn.hackclub.com/01a2a097-e6ac-792c-923f-ded086b97076/Screenshot%202026-12-22%20at%208.43.18%E2%80%AFPM.png)

> You've been staring at your screen for a litte while now. Take a quick break to rest your eyes and grab some water! Btw if you send the word "cookie" in a message (not a thread) in [#advent](https://hackclub.enterprise.slack.com/archives/C0CPEUY6RQV), I'll send you a unique cookie recipe for reading my guide 🍪!!
>
ANYWAYS NOW YOU HAVE A WORKING SLIDING BOX!!!

# Different Sizes
Oops! Did I forget?😱 I also somehow have a mini brick I need to package for a gift! This is about a 6th of a brick so I really need a smaller box. 

First I want to duplicate the part studio so I can keep my old box!

Now there are 2 ways I go about this.

## 1. Re-Dimensioning

I could go back to the sketch phase and redimension all of my lengths... this would take me a lot of time and kinds suck but could be useful if I wanted for different proportions.

## 2. Scaling

*OR* i could go into the tool search bar in OnShape and click search for "transform" and simply put how much larger or smaller you want the box, with 1 being the original height in ratio. I can put in 0.5 for a box half the size! This is the easier way to go about shrinking a build and can make things SO much less scary like when you use the wrong units!

|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a0c2-01d8-73e1-a4a4-5adf547d84f7/DAY9RESIZINGPHOTO1.png) |![](https://cdn.hackclub.com/01a2a0c2-0299-71ee-8cb3-3df79d24565e/DAY9RESIZINGPHOTO2.png) |

# Text Engravement
You have a functioning box!!... it just isn't very custom yet.

Let's fix that by engraving some custom text on the box! In this case, I want to write "To: Santa From: Kate" so let's start a sketch on the lid of the box and select the text feature on Onshape!
|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a111-86ba-7e68-9e75-e540095c4738/DAY9TEXT1.png) |![](https://cdn.hackclub.com/01a2a111-87d1-7145-bbc4-33411178749e/DAY9TEXT2.png) |

Once you're happy with your text, you can confirm the sketch and select the extrude feature with "Solid | Remove" to engrave the surface or "Solid | Add" to emboss it!

# ASCII Art
You may have seen [ASCII Art](https://en.wikipedia.org/wiki/ASCII_art) around, especially in websites and texts, but today we're going to apply it to CAD as well!

Using the text engravement tool and either pre-made Ascii Art or an Image to Ascii Art program, you can get some really cool art! I personally love the [ASCII Art Archive](https://www.asciiart.eu/$0), which has a ton of cool assets!!!

*As a general rule of thumb, please don't remove any artist's initials that they put on the work if you plan to use it 💖

Here's what some of the really cool ASCII Art looks like on my box with the text engraving!!

![](https://cdn.hackclub.com/01a2a111-4e8a-7026-a63a-7de1d5e619b0/DAY9ASCIIARTDONE.png)


# Final Touches

As a final touch, I changed to colors with Onshape's "Edit Appearance" feature to be more festive and presentable!!
|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a114-f72b-79fc-ab49-f82c4b216009/DAY9FINAL.png) |![](https://cdn.hackclub.com/01a2a114-f7e4-7dfa-b953-24297778754a/DAY9FINALIMG2.png) |

# Assembly 
Assembly is a place in onshape where you can put together (aka assemble) different parts you made together!!

On your project, there are a handful of tabs at the bottom. Select the one named "Assembly 1" and select the "Insert" feature!
|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a2a12b-0bbf-7546-b156-02d42ad66542/DAY9ASSEMBLE2.png) |![](https://cdn.hackclub.com/01a2a12b-0d67-73ea-99ba-5af431342708/DAY9ASSEMBLEA2.png) |
You'll see this pop-up! Click on the first box and move your mouse out to the center. You'll see a box following it, and if you click your mouse, it will place the box in the workspace!

Repeat this with the smaller box so that they're side-by-side like this!
![](https://cdn.hackclub.com/01a2a12b-0c86-7435-ae62-51780b975461/DAY9ASSEMBLE3.png)

>If you make changes to the boxes after this (ex. changing the scale, that change will also be reflected in the Assembly!)
>


# Make it your own!!
You have 1 custom and 1 regular sliding box now YAYAYYYYY! 🎉🎉🎉
Now it's time to make these boxes truly your own!!

Here are some ideas to make the boxes unique + some cool resources if you're stuck on what to do!👀
* Make some more ascii art or use shapes in onshape to make even more custom engravings
* Check out how to [use the decal tool in onshape](https://www.youtube.com/watch?v=NqTjfXXfbpU$0) to get very precise designs in Onshape (does not show in print or exported file)!
* Change up the shape for one or both of your boxes 
   * Make one of your boxes a unique shape using other shape tools in the first sketch or spline!
* Make a [different closing mechanism or latch](https://www.youtube.com/watch?v=XqwiB_6rqpA$0) for the box to close with!

Once you've added your own twists to the boxes, you'll be able to submit!!

Have fun and thank you so much for reading my guide!!!

# Exporting
*Written by  [@javi](https://hackclub.enterprise.slack.com/team/U0BBF2VMG5R)!!!*

We're nearly there! To submit at the end, you'll have to submit your "source files". The STEP file(s) we exported earlier only tells others the 3D geometry of the model, but not how it was made! **For Onshape, this is just going to be the link to your document (copy the URL)** which is already public by default so you're good to go.

If you used another editor, please export your source files and attach them in the submission form. For Fusion, for example, this would be a .f3d file!

# Uploading to Printables
*Written by  [@javi](https://hackclub.enterprise.slack.com/team/U0BBF2VMG5R)!!!*

Ok I promise we're ALMOST done! Now that you have your STEP files, we need to put them somewhere for the world to see. That's where [Printables](https://www.printables.com/) comes in! It's a website where people share 3D printable designs, and it's where you'll upload your ornaments! **This is also super important because you'll have to submit your Printables link to ship!**

## Making an Account

Head to [printables.com](https://www.printables.com/) and click **Log in** at the top to sign up for a free account (or log in if you already have one).
 
## Uploading Your Model
 
First, click the **Create** button in the top right corner of the page and select "Model".

|  |  |
| :---: | :---: |
| ![](https://cdn.hackclub.com/01a277d2-3774-7724-8b82-c14ec6c8e101/Advent%20(35).png)|![](https://cdn.hackclub.com/01a277d2-3539-7c4a-9680-385c60444924/Advent%20(36).png)|

Upload your STEP files and fill in all the required information, including adding a description, uploading a photo, selecting **"Other Arts & Designs"** as the Main Category, and selecting a **"Creative Commons - Public Domain"** license.

Once you're done, click on the toggle to switch from saving a draft to actually publishing!

<img src="https://cdn.hackclub.com/01a277d2-347b-7f93-8f3c-c83cfb0e58b0/Advent%20(38).png" width="400" style="margin: 0 auto">

Aaaaaand done! Your 3D models are published for the world to see :D











# 💖Credits: 
Inspiration and like the entire submission portion of the guide taken from [@javi](https://hackclub.enterprise.slack.com/team/U0BBF2VMG5R)'s awesome guide for Day 1's Snowflake Ornament Mission! (If you haven't already, I would really reccommend that mission it's so awesome omg!!)

I also used this [youtube tutorial](https://www.youtube.com/watch?v=m8zA0L8lXG8$0) to help refine my design for the functioning part of the box! This guy has some awesome CAD tutorials, so be sure to check them out!

Thank you to all my awesome artist friends who I saw doing Ascii Art and who inspired that portion of the customization!! Definitely one of my favorite parts of this guide!

And a big, big thank you to advent team that made this whole program possible!! 


















