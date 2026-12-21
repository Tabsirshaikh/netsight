# NetSight — 10-Minute Team Presentation Script (4 Speakers)

---

## Speaker 1 (~2:00)

Good morning everyone. Today we are presenting **NetSight**.

In India, many organizations — like the **Indian Navy**, **NIOT** (the National Institute of Ocean Technology), the **Geological Survey of India**, port teams, and marine robotics companies like **Planys** — already use underwater sonar machines, like side-scan sonar and multibeam sonar.

They use these machines to scan the ocean floor after cyclones or ship accidents, to find sunken wrecks, and to keep port channels safe and clean from heavy debris. At the same time, ocean pollution from lost fishing nets and seabed trash is a huge problem for marine life — in places like India’s Gulf of Mannar, lost fishing nets make up over **43 percent** of reef debris.

On paper, sonar sounds simple: send a boat, scan the seabed, and find the trash.

But in real life, **every single sonar survey runs into the exact same problem**: sonar pictures are noisy, blurry, and very hard to read. Rocks, sand waves, and mud can look just like a wreck or a fishing net.

So even after the boat finishes scanning, the team is still stuck with **two big unanswered questions**:
1. **First — Which marked spots are actually real?** That is the **false-alarm problem**.
2. **Second — Where the map looks empty, is the seabed truly clean, or did the sonar simply miss that spot?** That is the **blind-spot problem**.

Here are two real examples.

**First, a Baltic Sea ghost-net search.** A team scanned **58 square kilometres** and marked **549 suspicious spots**. Sending divers underwater is roughly **17 times costlier** than running a sonar boat — yet when divers checked **176** of those spots, **nearly half (82) were false alarms** like rocks and mud.

**Second, the Amelia Earhart and MH370 searches.** In 2024, a famous sonar picture of Amelia Earhart’s "plane" turned out to be **a natural rock**. And in the MH370 search, bright sonar hits turned out to be an **unrelated old wreck**, while steep slopes still left **unsearched blind spots**.

So if existing sonar tools still leave teams guessing like this, why isn’t a normal AI detector enough? Over to [Speaker 2 Name].

---

## Speaker 2 (~1:25)

Thank you, [Speaker 1 Name]. So why are sonar pictures so hard to read?

Unlike a normal photo, sonar uses sound echoes — and six everyday issues mess up the picture:

1. **Speckle:** Tiny sand grains create grainy static that looks like small trash.
2. **Look-alikes:** Rocks and sand waves cast shadows just like wrecks, and soft mud looks like flat nets.
3. **The nadir gap:** There is a dark blind strip right under the boat where the sonar misses the seabed.
4. **Warped shapes:** Objects near the boat look squashed, and waves stretch or drop image lines.
5. **Fading edges:** Far from the boat, pictures turn blurry, and big rocks hide things behind their shadows.
6. **Buried objects:** Side-scan only sees what sits on top of the mud, not things buried underneath.

That is why we built **NetSight** — not as another basic object finder, but as an **independent trust layer** on top of existing sonar surveys.

NetSight works across multiple sonar formats and clearly answers three things: **what was found**, **how likely each find is to be real**, and **where the survey was blind**.

We built it as an independent review service paid by the **project owner or insurer** — like a safety auditor, because no sonar company can fairly grade its own work. Offshore wind, cable, and search teams lose expensive ship days to false alarms.

---

## Speaker 3 (~2:25)

Thank you, [Speaker 2 Name]. Here is how we built NetSight.

First, NetSight reads raw sonar files and map images into one format, checking how reliable the GPS is — whether it came from the underwater sonar fish, the boat, or is missing, in which case it never fakes a map pin.

Next, it cleans the picture. Tiny one- or two-line signal drops are filled in, while bigger gaps stay marked **"not searched."** Because sonar floats above the seabed, sound travels **diagonally** down to objects, squashing shapes near the boat and leaving a dark water strip down the middle. NetSight finds the seafloor edge, converts diagonal distance into **flat seabed distance**, balances brightness across the image, and marks that blind water strip as unsearched.

To find objects, we trained the **`D-FINE-S`** AI model across **five sonar datasets** covering **mines, crab pots, human-sized targets, pipelines, and shipwrecks or planes**. Because sonar images are huge, NetSight slices them into overlapping **640-by-640 tiles** so targets aren't cut in half, then merges the boxes.

For every box, NetSight measures **five clues** for the reviewer:
1. **Shadow and height:** Looks behind the box for a dark shadow and estimates object height — never deleting flat nets that lack one.
2. **Texture:** Checks for repeating net-like mesh patterns.
3. **Lines:** Spots rigid edges like ropes, cables, or pipes.
4. **Ripple breaks:** Checks if natural sand waves are interrupted inside the box.
5. **Contrast:** Compares the box against 64 random seabed patches to see how strongly it stands out.

If the boat passes the same spot twice, NetSight matches repeat sightings using GPS error ovals and size, cutting duplicate errors from **36% down to 23%**.

Finally, we tested honestly. Most papers score 75–99% by testing on random images from the *same* survey. Our model scored **0.72** on training images, **0.53** on random splits, and **0.21** on unseen survey years. Testing strictly on **never-seen surveys**, **`v0.4` averages `0.42` out of `1.0`** across six datasets — reaching **`0.82`** on wrecks and **`0.62`** on human-sized targets, with a ghost-gear specialist lifting a shifted sensor from **`0.26` to `0.40`**.

Now, how do we decide what to trust and where the sonar was blind? Over to [Speaker 4 Name].

---

## Speaker 4 (~2:00)

Thank you, [Speaker 3 Name]. Finding boxes is step one — now I’ll explain our two main trust features: **honest confidence** and the **Search-Completeness Map**.

**First, how we calculate honest confidence.**  
Think of a normal AI detector like a friend who always exaggerates — he says *"I’m 90% sure!"* even when he’s only right half the time.  
To fix that, we ran our AI on past test surveys and kept a scorecard of how often it was *actually right* at each score. From that scorecard, we built a simple translation rule — called **Beta calibration** — that converts the AI’s exaggerated score into real-world odds. That cut our score error by more than four times, from **0.17 down to 0.04**. So when NetSight says **75%**, roughly 75 out of 100 finds really are real objects.

And to stop flooding divers with junk alerts, the team picks a simple **alert limit** — like *"show at most 2 alerts per square kilometre"* — and NetSight flags only the best finds inside that limit. Fixed cutoffs broke on **8 out of 12** surveys, while this simple limit held on **every single test survey**.

**Second, the Search-Completeness Map — showing where we could not see.**  
This is a colour-coded grid map over the seabed showing which areas were **well searched**, **partly searched**, or **blind**. We build it in three simple steps:
1. **Black out blind spots:** First, NetSight marks areas the sonar physically missed — like the empty water strip under the boat and dropped signal lines — as **"not searched."**
2. **Test the empty spots with real objects:** For areas that look blank, how do we know the AI didn't just miss something? We take **real sonar cutouts** of actual objects from past surveys, paste them onto empty mud and sand spots in the image, and run our AI again to see if it catches them.
3. **Colour the map:** If the AI catches most of those test objects in a spot, that square turns **green**. If noise or rough seabed hides them, it turns **yellow or red** — telling the boat to scan that patch again.

**Finally, ready-to-use outputs.**  
Every find gets a **search oval on the map** based on GPS accuracy, and every step is saved in a **locked, tamper-proof record** that never claims an area is "100% clear." Teams get **Google Earth and QGIS maps, a ranked dive list, a 1-page PDF report, and our Web Dashboard**.

With NetSight, teams stop guessing — they know **what to trust, what was missed, and where to dive next**. Thank you.
