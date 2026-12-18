# Daniel's Portfolio
**Course:** Digital Support & Security

### Contents
* [Week 1: About Me](#week-1-about-me)
* [Week 2: How I Solve Problems](#week-2-how-i-solve-problems)
* [Week 3: My Development Area](#week-3-my-development-area)
* [Week 4: Security, Ethics and Professional Responsibility](#week-4-security-ethics-and-professional-responsibility)
* [Week 5: Industry Inspiration & My Technical Direction](#week-5-industry-inspiration--my-technical-direction)
* [Week 6: Year 1 Reflection](#week-6-year-1-reflection)

---

## Week 1: About Me

### About Me
Hi, I'm Daniel. And I've been into computers since I was young, and I spend most of my free time learning about technology. I've got a lot of hands-on experience building, taking apart, and fixing PCs.

Outside of college, I do a bit of local IT support in my area. Some of which the main jobs I've done include:
* Building custom PCs, fixing broken systems, and doing deep cleans
* Upgrading RAM, installing SSDs, and swapping out CPUs
* Replacing screens and batteries on iPhones and iPads
* Removing viruses and fixing software issues

### My Strengths & What I'm Currently Doing

**What I'm good at:**
* **Physical Hardware:** I'm really comfortable working hands-on with PC parts and repairs.
* **Asking Questions:** I'm confident in my practical skills, but if I don't know something or I'm unsure, I'm not afraid to ask questions to get it right.

**What I need to improve:**
* **Studying:** Getting better at sitting down and revising theory, not just doing the practical stuff.

### Future Goals
* **This Year:** Focus on improving my study habits.
* **After College:** I want to start a Level 6 apprenticeship and work my way up to a Bachelor's degree with the experience.
* **Long Term:** Once I've got my degree and experience done, I want to move to Erbil, In Kurdistan.

---

## Week 2: How I Solve Problems

### Why Reflective Problem Solving Matters in IT
In IT, fixing any issue is only half the job understanding and *why* it broke and how you dealt with it is what actually makes you better at the job. Looking back at how you solved any problem stops you from making the same mistakes again and it helps build useful knowledge for next time it happens, and makes troubleshooting a lot faster under pressure. Employers don't expect junior technicians to know every answer straight away, they want to see that you can think through a problem logically, and when your first idea doesn't work then we can learn from past fixes.

### Structured Problem Mapping: ESP Server Ping Issue

- **The Problem:** During a ESP session with Pete, I could not `ping` my server from another PC on the network, even though I was still able to connect to it via Remote Desktop (RDC) without any issues.
- **First Attempt:** My inital thought was to verify basic network connectivity and checking that the server was on the right network, had a valid IP address, and was reachable from my PC.
- **Obstacles:** Normal network checks didn't reveal any fault because Remote Desktop worked fine, proving the physical connection was working fine. The obstacle was figuring out why one type of traffic (RDC) was allowed.
- **Changes in Approach:** Because RDC ruled out a hardware or IP issue, I stopped checking the cables and network settings and started escalating over to third line support and moved my focus to the firewall. I logged into the server via RDC and opened **Windows Defender Firewall** to check the inbound rules.
**pattern recognition** Recognizing that some connectivity (RDC working while ping fails) points straight to a firewall rule.

### Guided Thinking & Self-Evaluation

- **What Worked Well:** Using Remote Desktop to eliminate network issues saved a lot of time. Instead of restarting any network adapters or switching cables, I managed to find the issue which was the firewall.
- **What Could Be Improved:** Next time, instead of manually scrolling through every inbound firewall rule, I could check the firewall on powershell to see what could be causing it.
---

## Week 3: My Development Area

### Tools & Systems I Use
To get my Core 1, Core 2 and ESP Work Done, I depend on a few programs:
* **Microsoft Word & PowerPoint:** I use these for writing up my notes, and presenting to my friends.
* **Google Notebook:** I use this to summarize powerpoints and help me write it down, create quizzes and flashcards.
* **Cisco Packet Tracer:** I use this for networking labs to build, configure, and test network topologies virtually.

### My Confidence Levels (Most to Least Confident)
1. **Microsoft Word & PowerPoint (High Confidence):** I've used this since i was 10 and am pretty confident in making a powerpoint or writing my classwork down.
2. **Cisco Packet Tracer (Getting There):** I know the basics and can build networks, but I am trying to get better at using as we are mostly using this in ESP.

### How My Setup Helps Me Solve Problems
Having these tools helps me alot, especially for our **ESP (Employer Set Project)** prep. Using **Cisco Packet Tracer** It lets me make/test a whole network in a digital environment and test everything out safely before we actually build or touch anything in real life. If something breaks in Packet Tracer, it's easy to see why and fix it without messing up physical hardware. 

Moving forward, I want to become faster at using Cisco Packet Tracer so I can set up and troubleshoot networks without breaking too much. I am also keen on learning Windows Server, Hyper-V, Linux and VLANs.

---

## Week 4: Security, Ethics and Professional Responsibility

### Case Study: Change Healthcare Cyberattack
A real-world example would be why cybersecurity matters is the **Change Healthcare ransomware attack**. Hackers got into their systems because a remote access portal didn't have Multi-Factor Authentication turned on. 

### The Impact on the People, Companies, and Society
* **What it did to Individuals:** Millions of patients had their private medical and personal data stolen, and many couldn't get their prescriptions or treatments paid for on time because the systems were offline.
* **The aftermath for busniesses:** Pharmacies, hospitals, and clinics lost alot of money as they couldn't process insurance claims for weeks, while Change Healthcare had to pay billions for damages done to the company.
* **Bigger picture for society:** It showed how one weak thing in a major IT system can stop healthcare across an entire country and cause real-world chaos to regular people.

### The Responsibility in Tech You should take 
When you build or support IT systems, you are responsible for protecting people's data.
Some companies and IT workers can prevent attacks like this by:
* Keeping systems patched and updated.
* Backing up data properly and locking down network access so one hacked account can't take down the whole system.

### Professional Behaviour & Company Values
For me, acting like a real IT professional comes down to how YOU handle yourself on the job:
* **Staying Calm Under Pressure:** When systems break or things get stressful, panicking doesn't fix anything. You have to stay calm and focus on the fix.
* **Getting On With the Work:** Staying quiet, focused, and not talking too much when there is a job to do.
* **Respect & Fairness:** Treating everyone the exact same way as a colleague, no matter who they are, and keeping unhelpful personal thoughts to yourself so the team works well together.

---

## Week 5: Industry Inspiration & My Technical Direction

### Careers & Companies I Am Interested in. 
My main goal in the tech industry is to become either an **IT Engineer**, **Network Engineer**, **IT Support engineer** or **Systems Engineer**. When I'm looking at major companies in my opinion I see **Cisco** and **Oracle** stand out the most because of their hardware, networking infrastructure, and how database/cloud systems run in almost every major business. Another area where I want to work IT in is in international oil & gas companies, Telecommunications and technology companies, embassies and large organisations rather than picking local IT support jobs in the future.

### How My Interests Have Grown
Before starting this course, I mostly focused on single PCs and building them, repairing hardware, and fixing simple OS issues. Since starting DSS, I have been more interested in **Networking** and **Windows Server**. Seeing how lots of computers connect together and get managed from a central server is interesting.

### Next Steps for My Technical Skills
As my interest in networking has grown, there are two specific things I want to learn and try figure out next:
* **Making Ethernet Cables:** I want to learn how to properly crimp and wire up RJ45 Ethernet cables.
* **Setting Up Subnets:** Getting confident with IP addresses and subnets so I can properly split up and organise networks.

---

## Week 6: Year 1 Reflection

### Looking Back So Far
I am at my best when doing hands-on work and practical troubleshooting at home. Fixing physical PC hardware, checking firewall rules, or testing setups in Packet Tracer, I like figuring out how systems actually work. Over the few weeks, my interests have grown from just fixing computers to wanting to understand networks with Windows Server 2019.

### What It Means to Be an IT Professional
This year taught me that being an IT Professional isn't just about knowing how to fix a computer. You have to be confident in what you know, make smart but informed guesses when diagnosing a problem, and with also staying calm and respectful with everyone.

### What I want to promise myself to do for Year 2
* **Grades:** Pass all my exams with **at least a B grade**.
* **Technical:** Learn how to make a subnet, making Ethernet cables, and using Cisco Packet Tracer and Windows Server.
* **Next Step After College:** I will use my grades to try land a **Level 6 Degree Apprenticeship** so I can start working as an IT Engineer.
