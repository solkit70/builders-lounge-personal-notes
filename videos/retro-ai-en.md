# What If You Asked AI to Bring an Old Computer Back to Life?

**English** · [한국어로 읽기](retro-ai.md)

**Read this before you watch Sung-Jin Kim's talk, "Enjoy Retro Computing with an AI Agent"**  
Builders Lounge online meetup · December 22, 2026 · [Open the 7 slides](http://braintraining-boardgames-319297116860.s3-website-us-west-2.amazonaws.com/retro-by-ai/#1)

▶ **[Watch Sung-Jin Kim's talk (YouTube, 14 min)](https://youtu.be/NFXIBhetp3E)** · In Korean, with English subtitles on screen

![Slide 1: cover, Enjoy Retro Computing with an AI Agent](images/retro-ai/slide-1.jpg)

You find some old photos. The files are fine, and you still have the program you used to edit them. But what if that program only runs on a 30-year-old computer? You finally get it on the screen, and now you can't remember which key opens a photo.

Sung-Jin Kim ran into something similar. He wanted to go back to the games and programming tools he used to enjoy. Some he gave up on while installing them. Others he did install, then dropped because he had forgotten how to use them. This time, he tried it with AI.

> But it turns out I can just ask the AI, "How do I do this?"
>
> — Sung-Jin Kim, 06:07 in the original recording (translated from Korean)

**You can start the video with just three ideas in mind.** An emulator recreates the behavior of an old computer inside the one you use now. An operating system runs programs and manages files inside it. An AI agent uses the tools you allow it to use: it changes settings, looks at what happens, and chooses its next step. The moments to watch for are not the ones where the AI knows the answer right away, but the ones where it fails and tries again.

## 1. Two people can remember the same game on different computers

**[Slide 2](http://braintraining-boardgames-319297116860.s3-website-us-west-2.amazonaws.com/retro-by-ai/#2) · From the Apple II to the IBM PC**

![Slide 2: From Apple II to MS-DOS](images/retro-ai/slide-2.jpg)

Today, when you change phones, you look up the same app in the app store. In the early days of personal computers, it mattered much more which machine you owned. Each kind of computer understood different commands and drew the screen in its own way. To make a game run on another machine, its makers often had to rework the program for that machine. This is called **porting**.

| Year | What happened? | Where it meets the talk |
| --- | --- | --- |
| [1977](https://www.computerhistory.org/timeline/1977/) | The Apple II arrived, with the keyboard and computer in one case. | Sung-Jin remembers using Apple II software in Korea on a Sambo TriGem 20. |
| [1979](https://www.computerhistory.org/timeline/1979/) | VisiCalc, a spreadsheet for the Apple II, arrived. | You will soon see how a home computer became a tool worth using at work. |
| [1981](https://www.ibm.com/history/personal-computer) | IBM announced the first IBM PC. Its technical details were published, and compatible machines and add-ons multiplied. | The PC/AT compatible he later bought for a C class belongs to the next generation of this family. |

**Compatible** means that products from different companies were made to work with the same programs or devices. How well they matched varied. When he says it was hard to follow a C class on an Apple II, he is describing his own equipment and class at the time.

## 2. Do you need the old operating system to play an old game?

**[Slide 3](http://braintraining-boardgames-319297116860.s3-website-us-west-2.amazonaws.com/retro-by-ai/#3) · Cross Fire and Lode Runner**

![Slide 3: DOS games without old hardware](images/retro-ai/slide-3.jpg)

Sung-Jin discovers, years later, that games he played on the Apple II also had DOS versions. Two ideas meet here. First, someone had made the game for a different machine. Then, to run that version on today's computer, he uses **emulation**, which imitates how the old machine behaved. Porting changes the program. Emulation provides the surroundings the program expects.

It helps to tell apart three names that contain "DOS."

| Name | What is it? | What does it do? |
| --- | --- | --- |
| MS-DOS | An operating system made by Microsoft | You typed commands to find files and run programs. |
| [DOSBox-X](https://github.com/joncampbell123/dosbox-x) | An emulator that grew out of DOSBox | It provides the behavior of an old PC and a basic DOS environment. If a program runs in that built-in environment, you can start without installing MS-DOS. |
| [FreeDOS](https://www.freedos.org/) | An independently developed, open-source operating system compatible with DOS | It provides the commands and features that DOS programs expect. It is not MS-DOS released by Microsoft under a new name. |

For example, when the talk mentions "mounting a disk," does it mean putting a real floppy disk into a laptop? No. If you have a **disk image**, a single file that holds the contents of an old disk, the emulator can make that file look like a disk. This is called **mounting**.

## 3. Why was it so hard to put two words on the screen?

**[Slide 4](http://braintraining-boardgames-319297116860.s3-website-us-west-2.amazonaws.com/retro-by-ai/#4) and [slide 5](http://braintraining-boardgames-319297116860.s3-website-us-west-2.amazonaws.com/retro-by-ai/#5) · From installation to Hello World**

![Slide 4: Installing software was the hard part](images/retro-ai/slide-4.jpg)

Old programs sometimes came on several installation disks. Even after installing, you had to tell the program where to find its files and how to use memory. Sung-Jin recalls that with the wrong memory settings, building even one short program took a long time and ended in errors.

![Slide 5: UNIX-style tools and RHIDE inside DOS](images/retro-ai/slide-5.jpg)

Look at the blue window on the screen. If you follow how the text a person types there becomes something the computer does, the product names start to fall into place.

1. **Write.** A person writes, in a programming language called C, an instruction to show a greeting on the screen. The `hello.c` in the talk is the **source file** that holds this text.
2. **Build.** A compiler translates the source code into a form the computer can process. The translated parts are joined with other code they need, and the result is an executable file. If something goes wrong here, you won't see the greeting yet.
3. **Run.** You start the program and check that `Hello World` appears as expected. This is a stronger test than seeing the installer finish, because writing, building, and running all had to work.

**Turbo C** was an older C tool that let you do all of this in one place. A workspace like that is called an **integrated development environment (IDE)**. **RHIDE**, which Sung-Jin brought back, is also a workspace where you write code and move through menus with the keyboard. The two look so alike that even his old hand movements came back to him.

This is where **8-bit, 16-bit, and 32-bit** come up. Here, you can take it to mean that the size of the whole numbers a computer handles at once, and the way it writes memory addresses, changed from one generation to the next. Twice the number does not make every program twice as fast. To use a newer processor's features from an old operating system, you also needed tools to bridge the two.

[DJGPP](https://www.delorie.com/djgpp/) is one example. It is a set of development tools that let people build 32-bit programs while still using DOS on a 386 or later PC. **GCC** is the tool in that set that translates code, and **Bash** is where you type commands. The slide title "UNIX-style tools inside DOS" means that a way of working people knew from another system could be used in DOS too.

Now go back to the errors at the start. What interested the speaker was that the AI changed a setting, reopened the program, and tested it again. The talk does not say exactly which values it used. What we can take away is this: **choose one small test that tells you right away whether it worked.**

## 4. If you know Excel, why would a spreadsheet stop you?

**[Slide 6](http://braintraining-boardgames-319297116860.s3-website-us-west-2.amazonaws.com/retro-by-ai/#6) · VisiCalc**

![Slide 6: a VisiCalc screen](images/retro-ai/slide-6.jpg)

Imagine a small bakery. If it sells 80 loaves a day at $3 each, it takes in $240. What if the price goes up to $3.50 and sales drop to 70? Now it takes in $245. In a paper ledger, you write out the math again each time. In a spreadsheet, you enter the relationship "price × quantity" once, and the result updates whenever you change a number.

Now connect the cost of ingredients, the rent, and the number of days open each month. The owner can ask "What if...?" and get a new answer each time. That is [why VisiCalc stands out in the history of business computing](https://www.computerhistory.org/timeline/1979/). Yet even someone at home in Excel today might not know where to begin on that old screen, whether to save a file or to enter a formula.

Here Sung-Jin found another use for AI. Earlier, it helped him install things. This time, he asked it on the spot about commands he had forgotten. You could ask in a similar way:

> I'm looking at VisiCalc for the Apple II. I want to put a price and a quantity in two cells and show the sales total in a third. Tell me one step at a time which key to press first and what I should see on the screen next.

We wrote this example to explain the idea. If you tell the AI what actually appears on your screen, it is also easier to notice when it is describing a different version.

## 5. What if the original code is gone?

**[Slide 7](http://braintraining-boardgames-319297116860.s3-website-us-west-2.amazonaws.com/retro-by-ai/#7) · Old software and the question of trust**

![Slide 7: AI can repair old software](images/retro-ai/slide-7.jpg)

Later in the talk, the participants think of old company systems and a game development kit left in storage. A **mainframe** is a large computer built to handle a great deal of work reliably. **Fortran** has long been used for scientific calculation, and **COBOL** for business operations. Suppose an old program is still running behind a web page, and it is hard to find anyone who can explain what it does. What then?

Sung-Jin describes using AI to change how an existing executable file behaved. These terms go by quickly:

| Term | How to tell it apart |
| --- | --- |
| Machine code | The commands a processor handles directly. |
| Assembly | A language that writes machine commands as short symbols people can read. |
| Reverse engineering | Studying a finished product to work out its structure and how it operates. |
| Decompiling | Analyzing something like an executable file and rebuilding it in a higher-level language that is easier to read. It may not bring back the original variable names or the developer's notes. |

Try to separate **what was actually done from what might be possible**. The experience in the talk is about one particular program. The talk did not test whether a company's core systems could be repaired safely without people, or whether changing an AI model's weights really improves it. Weights are numbers an AI has learned, and they play a different role from the machine commands in an executable file.

There is a gap between "it runs again" and "it calculates correctly, as it used to." With the bakery spreadsheet, you can enter 3 and 80 and check for 240, then change the price and see whether the total changes too. With an old business program, you need to compare it against cases where you already know the answer, and you need a way back to the original. This is where the experience of someone who remembers the correct result matters.

## What would you bring back?

Think of one old file, or one tool you used to love. Write down which computer you used it on, how far you got the last time, and what you would see on the screen if it worked again. Those three lines can be your first question to an AI.

▶ **[Now watch the talk (YouTube, 14 min)](https://youtu.be/NFXIBhetp3E)**

*This viewing guide was prepared by Catch Up AI from Sung-Jin Kim's talk at the Builders Lounge online meetup and the conversation that followed. The photo and bakery examples were added to help explain the ideas. Slide numbers follow the original slides. This is an English version of the [Korean guide](retro-ai.md).*
