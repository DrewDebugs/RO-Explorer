# Presentation transcript: YouTube auto-generated captions, verbatim
# Video: https://youtu.be/i-FC-YV2ecM (AI Project Separation Processes, 24 min)
# Copied by the student from YouTube (…more → Show transcript). Each caption line is kept word for word with its
# timestamp; only the spoken-out copy of each timestamp that YouTube adds for screen readers (e.g. "1 minute, 5 seconds")
# was removed. The unedited paste is in docs/transcript-youtube-raw.txt.

0:00  Hello. Today I'm going to be talking about my AI project. And the purpose of this project was to explore the

0:08  capabilities of AI. So what I had AI do was I gave it a prompt based on a separation process. And then I had it

0:16  build a website, which is the website you're looking at right here, based on the prompt. And I did this with Claude

0:25  Opus 5.5. I also later will talk more about like the whole AI process and how

0:33  I used Muse AI to compare to the Claude Opus 5.5 and they critique each other

0:41  and I also had to implement the plan itself.

0:44  So the project that I had claude build was um reverse osmosis and turning the water in the ocean into drinking water.

0:56  And it's about how seawater reverse osmosis pressure turns salt water into drinking water and how why you can never

1:05  recover all of it and also the water cost. Um Claude wrote this using Python and yeah let's get into it.

1:15  So the overview like I said this is an AI project um

1:22  and it was made to do a separation process course inside of it and it also is for me to better understand the

1:31  capabilities of AI and be able to explain what my AI did. So,

1:38  like I said, what Claude did was it used Claude code to

1:44  build a um to build the website and then push that

1:52  in a cloud session linked to GitHub repository and then Muse was then used to critique

1:59  the plan and audit the decision log and also write its own independent version.

2:06  And the GitHub actions runs tests on every change and publishes the website to GitHub pages.

2:19  Um, so things that I did were I would like

2:30  select like if I want to use the Vanhoff equation or

2:39  like I would also I prompted it so I gave it what I wanted it to do and provided the course assignment to it. I

2:48  um had to go through and verify sources and

2:56  yeah that was my whole job was basically to just control and prompt the AI and like I said I'll talk about it later a little bit more about like the

3:04  comparison between the AI models and like what I did

3:11  so why reverse osmosis matters reverse osmosis is very important because 95

3:19  million meters cubed of fresh water per day comes from desalination and 70% of desalinated water comes from reverse osmosis.

3:29  And there's about 16,000 operational desalination plants.

3:35  Um here are some examples of plants and the these are the largest RO plants.

3:45  So we got Tawi and then we have Sorak 2. Sorak and Carbad

3:53  and these produce a lot of fresh water a day as you can see.

3:59  So these are some example industries and you can see that some of them use seaw

4:07  water some use potable reuse and that's like waste water treatment and then some of them use like ultra pure water and

4:16  that's more like companies cleaning the water for their own like use. So like a semiconductor.

4:27  [snorts]

4:28  The [clears throat] membranes are almost all a thin film composite polyamide film that's rolled into a spiral wound element.

4:38  And they're pretty industry standard from major suppliers like film tech which is

4:47  Dupoint and tore

4:55  where reverse osmosis is used is mainly like I said seawater desalination and then there's brackish water which is

5:02  ground water. There's potable reuse, so waste water, and then ultra pure water, which is things like semiconductor and power plants and pharmaceuticals.

5:13  So yeah, let's get into the theory. The theory behind this is that salt water

5:20  has a lower chemical potential than the water of than pure water. So separated

5:27  by membrane, the water is going to want to flow to the salt side until the salt

5:34  side is at a higher pressure. And so this is the osmotic pressure.

5:42  And the reverse osmosis is the other way around. So you're using

5:49  force or pressure to push the fresh water through the membrane.

5:56  Um and uh that's the Vanhoff equation I was talking about.

6:04  So we have the reverse osmosis uh pressure and

6:12  that has to be the pressure has to be greater than the osmotic pressure.

6:20  So the water actually pushes out.

6:24  So in this case we have this equation for the osmotic pressure and it equals I

6:31  over concentration over marity time R * temperature and I would be two ions per NAC and

6:42  that's because Na and Cl and then of course we have the concentration and the marity

6:49  and we also can talk about the Pitsler model

6:55  and that's this equation right here and the this has the marity

7:03  and different constants and this one's more for like the Vanhoff is very textbook

7:11  um for the the Van Hoff is very textbook and

7:17  the Pitler is very like it's more in tune with um actual

7:28  actual reality. So what I'm going to do is later when I'm showing you the model, there's a switch that I had AI implement

7:36  and that's actually I picked it to use the Van Hoff with a switch for the Pitsler model.

7:44  So yeah, I'll talk more about that later. And then now we're going to talk about membranes. um the membrane. So the solution diffusion.

7:55  So this is about how fast the um water and gets through and this shows like

8:05  things like um the CP which is the flow the flux of the salt over the flux of the water. And

8:15  we also know that um water moves with the pressure and the salt moves with the concentration.

8:22  And that's mainly what the solution diffusion is about is just how fast the water moves through the salt.

8:32  And of course a higher pressure gives pure water.

8:37  So yep. And then for the concentration polarization.

8:47  So this is the same like boundary layer type problem from heat and mass. But this is has to do with like the more

8:55  salt. So the more water that leaves through the membrane, the more salt that's left behind and the salt piles up

9:02  in a thin boundary layer and the concentration of the membrane surface is higher than the bulk.

9:12  And the reason this is going to prevent um this is going to cause like

9:20  less water to flow and almost to the certain point where you're not going to have as much water flux at all.

9:29  So this has to do with the perance and

9:34  the salt building up and causing less uh water flux.

9:44  So now going to the one pressure vessel.

9:46  This is about how a 8 in pressure vessel holds several elements. It will use like seven uh

9:55  elements and then this is about how it'll change throughout the length. And

10:03  this is like the brine is going to get saltier. And then

10:10  of course the osmotic pressure is going to or the osmotic flux, no the osmotic

10:17  um pole is going to increase and then the pressure is going to drop and this kind

10:25  of goes into the pinch. So this is kind of like at a certain point

10:33  there is like a limited um recovery and this is because you just can't add any

10:39  more membrane to even recover more because at a certain point

10:47  the brine is going to have so much osmotic pole that the water flux would just stop.

10:54  And that's what this is about is and then the consequences of that model. So the

11:04  Rmax and that's the maximum recovery is kind of like this is the reverse osmosis

11:13  version of a pinch in the McCabe theal analysis. there's an operating line that touches the equilibrium curve and that

11:21  needs infinitely more stages. So, kind of like that, you can't just you can't add enough membrane to actually keep

11:31  going. So, with a leaky membrane though, the flux never quite stops because the

11:38  brine like lets some salt through and it'll be slightly less concentrated than

11:44  the ideal. So it could go past the R max which is for an ideal membrane

11:52  it wouldn't be able to and then of course at the vessel level rejection

11:58  is not always improved by more pressure and I'll definitely show more about the

12:05  pinch when we get to the model. So for energy we have um

12:12  we have a version with an energy recovery device and then a version with I mean a version without an energy

12:20  recovery device and a version with an energy recovery device. And the energy recovery device is important because

12:26  you're using a lot of energy just to um use the high pressure pumps needed to

12:35  uh push through the membrane. So with the energy recovery, you're saving a lot of energy

12:43  and I have a chart of that that I'll show you in the model. But also this goes into the thermodynamic minimum. And

12:52  the thermodynamic minimum is is about the amount of energy used and if everything was perfectly reversible.

13:05  So um we have the thermodynamic minimum min

13:12  minimum and we also have with an erd and without an erd.

13:23  So this model lays out um salt is naaccl only real sea water has many more ions that would have to be dealt with. um AB

13:32  and K are constant along the vessel and the membrane compaction under pressure is ignored and these are things that we would have to deal with in real life

13:40  scenarios. The vessel is a 1D channel and obviously that's not going to be true in a real world scenario. Fing and

13:48  scaling are not modeled. Um so they they're they have to design them to deal

13:55  with particles and organics and bofilms stuff like that. And the Vanhoff and

14:02  Pitzler models estimate marity from grams per liter and ignore temperature dependence of the pitsler parameters.

14:12  All right, we're now here to the interactive model of a one pressure vessel.

14:19  So if you notice right away, this is just uh the seawater preset. You can see

14:26  that the water flux and local rejection are both dropping. So as you get more

14:34  and more along the vessel, you have more rejection and you have less uh water flux. And like I said, this is due to

14:43  the salt buildup in the brine. And yeah, that that's showing you right here

14:50  with how the concentration of the salt is increasing in all the different areas like the

14:58  membrane surface and the bulk and also the local permit. So the salt water flow

15:04  over the uh water flow um the pressure versus osmotic pressure.

15:13  So, as you can see, the feed pressure is way up here, and it's pretty constant,

15:21  and then the osmotic pressure in both places begins to build up and

15:30  almost make it to the feed pressure. And then the concentration polarization is of course going to decrease because

15:39  um the concentration of the membrane

15:46  divided by the concentration of the brine is going to decrease along the vessel.

15:54  So, here's the specific energy I was talking about with um this is a pump and no energy recovery

16:02  device. And as you can see, that's a significant amount more energy use than with an energy recovery device. And then

16:11  we have some other examples here like minimum ideal rejection and minimum actual separation and stage single stage

16:20  bound and we have one of the recovery versus feed.

16:29  So that's just for seawater. Now if I go to the pinch demo and notice you get all the warnings because it's above the 90%

16:37  of the thermodynamic limit and um

16:46  the local flux falls below 1% of the inlet valve.

16:52  So right here we have a pinch and we notice that the pinch comes from the rejections at 100% and

17:00  um the water flux slowly goes to zero

17:09  and that's the pinch is the infinite amount of membrane you would need to keep it going and like I said the

17:17  membrane and the bulk are slowly becoming becoming like one with each other in the concentration chart.

17:29  And then right here we have the pressures. They're meeting together and they're all going to be like the same at

17:38  the pinch and then the concentration is flattened out.

17:48  So for the economics we just have an example of you can put in input whatever you want and it'll show the cost. So

17:57  here we have the electricity you can move that around to show the different dollars per kilowatt an hour and then

18:06  you can also do things like the membrane element and the plant capacity and also the availability.

18:15  So, as you move those things around, the cost is going to change and the power is going to change. And those are all going to show you the capex. And it also has

18:24  things like interest rate, plant life, um, membrane life, fixed,

18:31  O, and M, my bad. And then

18:38  yeah so you can basically design the cost for plant based on like size and

18:46  availability and the price of electricity.

18:54  So validation um this was like implemented an

19:03  independent implementation was written with sci and like I said I these are all the values

19:11  that I verified here's the AI log so the plan I started

19:18  off using um claude on desktop and then I switched to web because I didn't have GitHub installed and I wanted to have it

19:27  implement the plan using GitHub. So I I had actually never done anything like this before. I hadn't done a AI project

19:36  or had AI code anything. I didn't even have a GitHub GitHub. So I had to set all that up. And then also the critique

19:44  by the second AI model that was done with Muse.

19:50  And so I asked Claude to review the course lectures to find out what um the

19:59  instructor wanted for this project. And then I chose uh reverse osmosis based off his list.

20:09  And I made a plan and the the plan was to use Van Hoff with a pencellor option which I did not show you.

20:23  Right here is the switch and it can switch to the it can switch to the pitler option

20:33  and I also from there I had approved the plan before any code was written and then I

20:42  had clawed code filled it milestone by milestone and it had the pass test and check the

20:50  results on the browser. I Ed to design like more ocean theme and animations and also I had to add indust industry examples.

21:00  Uh I checked all 48 sources against the data sheet and then I had muse critique it. So

21:09  there were c some differences. Uh the plan was implemented by twice by two different AIs. So it was CL claude opus

21:17  5.5 in cloud code and then that built the whole site and then Muse independently wrote another model and

21:26  tested like made a decision log from and the two agreed to better the one

21:34  part with the Vanhoff osmotic pressure but the

21:42  um they slightly differ in ways And the comparison also caught mistakes on both sides. So the Muse model ignored

21:50  temperature and the recovery rose in cold water and that's the opposite of a real membrane. And the Muse caught

21:58  errors and claus documentation like the mality error and the three decision entries whose wording did not match the test actual check.

22:11  Uh the test caught um this is what was caught in the plan

22:18  and the plan expected to observe rejection to rise steadily with pressure feed with feed pressure. The model

22:27  showed a maximum at high pressure near 75 bar and the explanation was kept as a

22:33  teaching point and then the plan's root finder tolerance was too loose

22:41  and it was then tightened and a test was recovered.

22:47  a test of recovery with limit of 1,00 times the membrane area failed because the pinch happened within millimeters.

22:56  So, the grid could not resolve.

23:01  Um, here's where I'm going to put this presentation once I finish the video and the transcript of the YouTube video. And

23:08  finally, we have the references and credits.

23:13  So here's all the websites and books and stuff that were used. And the softwares

23:19  that were used were Pyode and NumPy, Plotly,

23:26  uh, CEX and then Sci and Pi test.

23:35  Yeah.

23:37  So this is my AI project and I really I learned a lot about AI and using it to code because I like I said I'd never

23:45  done that before. It was a really good experience for me to dive into and really see the capabilities of AI and where it has flaws.

23:54  And yeah, thank you for watching.
