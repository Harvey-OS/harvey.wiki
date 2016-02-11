## Google Summer of Code

Welcome to the Harvey OS Google Summer of Code 2016.

## Why Harvey OS?

Over the years, operating systems have grown and evolved, but some good things seem to have been left behind. The purpose of Harvey is to bring the good ideas of Plan 9 up to the present, by applying more modern technologies (such as C11) and techniques (code review, continuous integration) to the GPL release of Plan 9. Our goal is to make development easy and friendly without compromising the software design that makes Plan 9 great.

Harvey is a great opportunity to learn how the original Unix authors thought Unix could be improved. Harvey now uses tools most of you will recognize, such GCC/Clang, gdb, Gerrit, and Coverity. The code, though, is still the classic Plan 9 system with essential concepts like file servers, unified protocol 9P, everything's implements a file interface, etc.

By contributing to Harvey, you can learn how to write kernel drivers, port drivers from other systems, create native programs in C or Go, port programs from another Unix-like system, write a new windowing system, and experiment with filesystem protocols. And, if you change the kernel you can debug your changes using gdb on the Harvey kernel itself, which makes it really easy to see how things work.

We have a Go port; we're working to have native GCC toolchain as well. And, as mentioned above, the kernel can be debugged with GDB. Our build tool lets you build the entire system--kernel, libraries, commands--in seconds. Our system call convention means that some Linux binaries can also run in Harvey.

We intend to make better performance measuring and debugging tools, improvements to the TCP/IP stack, new devices (file servers), port X11, and more. Our goal is to have a system that’s easy and “friendly” to work on, so people can adapt it to what they want, rather than having to adapt themselves to the OS.

## Harvey contact

If you are interested in becoming a GSoC student, please contact the [Harvey OS mailing list](https://groups.google.com/forum/#!forum/harvey).

If you need to contact someone directly, [Ron Minnich](mailto:rminnich@gmail.com) is the GSoC admin for Harvey.

## Why to work on Harvey for GSoC 2016?

- Harvey offers you the opportunity to work with easy-to-understand code in the heart of the operating system, the kernel; getting up to speed on Harvey’s kernel is far easier than the Linux kernel.
- Harvey is a team of enthusiasts spread through Europe and the US, so no matter your timezone someone will probably be around to help.
- Our community is growing, but the work is growing too--lots of projects to choose from!
- You can work on almost anything that interests you: networking, kernel, security model, file servers, on-disk file systems, kernel drivers, memory management, web browsers, X11, and friends...

## GSoC students requirements

What will be required of you to be a Harvey GSoC student?

Google Summer of Code is a full (day)time job. This means we expect roughly 40 hours per week on your project, during the three months of coding. Obviously, we have flexibility, but if your schedule (exams, courses) does not give you this amount of spare time, then maybe you should not apply.

- You don’t need to have Plan 9 experience, but you should be comfortable with developing under Linux/Unix.
- By the time you have submitted your application, you should have downloaded, built and booted Harvey in QEMU, VMware Fusion, or on real hardware--please email the mailing list a screenshot or the serial output. This lets you get right into developing once you’re accepted.
- We use Gerrithub.io for code review. Please familiarize yourself with the process (they have good documentation)
- To pass and to be paid by Google requires that you meet certain milestones.
* First, you must be in good standing with the community before the official start of the program. We suggest you post some design emails to the mailing list, and get feedback on them, both before applying and during the "community bonding period" between acceptance and official start.
* You must have made progress and committed significant code before the mid-term point and by the final.
- We require that accepted students to maintain a blog, where you will write about your project weekly. This is a way to measure progress and for the community at large to be able to help you. SoC is not a private contract between your mentor and you. http://blogs.harvey-os.org/
- The student must be active on Slack and the mailing list, the student must also be in contact with their mentor via Google Hangouts or some other real-time face-to-face communication tool.

We don't expect our students to be experts in their problem domain, but we don't want you to fail because some basic misunderstanding was in your way of completing the task.

## Ideas

#### Kernel:
- **Finish the C2011 standardization**
By converting Harvey code to C2011 compliance, we can build it with Clang as well as GCC.

| Level     | Skills |
| --------- |--------|
| Easy, Mid       | C      |

- **Improve network stack**
The existing TCP/IP stack is very easy to understand, but performance is not great. This project would involve finding and implementing optimizations for Harvey's TCP/IP system.

| Level     | Skills |
| --------- |--------|
| Mid       | C, Networking      |

- **Finish Harvey's mmap support**
Harvey has a partial implementation of mmap which is implemented with an external pager, as opposed to the more common kernel-based pager of Unix and Linux.

| Level     | Skills |
| --------- |--------|
| Mid       | C      |

- **Explore other file system protocols**
Harvey uses 9P for all file operations. 9P is very flexible and easy to work with, but the performance is not great. Work is already under way to improve 9P performance, but adding good support for other fast networked file systems would add some much-needed flexibility to Harvey.

| Level     | Skills |
| --------- |--------|
| Mid       | C, networking, possibly other languages      |

- **Port perf** to Harvey
We have a profiler already, but perf is an especially powerful profiler that would be useful for Harvey.

| Level     | Skills |
| --------- |--------|
| Mid       | C      |

- **Intel HD Audio driver**
Intel's HD Audio devices are the most commonly used audio hardware in modern systems. A driver for Harvey would give us audio capabilities on a wide range of hardware.

| Level     | Skills |
| --------- |--------|
| Mid, Hard       | C      |

#### Graphical environment:
- **X11 port.**
Today, the window system most used in Linux/BSD world is X11. With an X11 port, we could start porting a lot of graphical tools plus window managers and desktops.
Project page: http://www.x.org/wiki/
Previous ports for Plan9: https://groups.google.com/forum/#!topic/comp.os.plan9/1eXK5VH0hiQ

| Level     | Skills |
| --------- |--------|
| Mid, Hard       | C      |

- **Wayland/Weston port**
X11 is pretty useful, but it's also a very old and crufty architecture. In the Linux world, they're working on a replacement: Wayland, which has a reference implementation called Weston. Bringing Wayland to Harvey would give us greater inter-operability with other operating systems.
Project page: https://wayland.freedesktop.org

| Level     | Skills |
| --------- |--------|
| Hard      | C      |

- **Tiling window manager for native devdraw**
- **Port or develop from scratch a GUI toolkit.**
Although Plan 9 emphasizes graphical interfaces, it does not provide much assistance for writing GUI applications compared to modern GUI toolkits. By porting or writing a featureful toolkit, you will enable programmers to more easily create graphical applications.

| Level  | Skills |
|--------|--------|
| Mid, Hard | C, Go |
- **Update Rio with a new toolkit and a modern look.**
Rio is the Plan 9 windowing system. Although Rio has many fans, it would be good to have a "next-generation" Rio as a more friendly default for new users.
Source code: https://github.com/Harvey-OS/harvey/tree/master/sys/src/cmd/rio

| Level     | Skills         |
| --------- |----------------|
| Easy, Mid | C        |

#### Porting tools:
- **Port commonly used tools** through new APEX (ANSI POSIX Environment neXt), such as vi, emacs, and other well known and useful CLI programs.
One of the most important goals of Havey is to bring the POSIX world tools to plan9. To do this, we have the APEX library. It would be very important for Harvey OS to have so common tools like vi, emacs, bash, ...
Source code: https://github.com/Harvey-OS/ape

| Level     | Skills         |
| --------- |----------------|
| Easy, Mid | C, C++         |

- **Finish the Go port and get Harvey on the Go dashboard**
Go is an open source programming language developed at Google. Go will be a fundamental part of Harvey OS so it would be nice to finish the port.
Source code: https://github.com/Harvey-OS/go
Instructions: https://github.com/Harvey-OS/harvey/wiki/Go-on-Harvey

| Level  | Skills         |
| ------ |----------------|
| Mid    | Go             |

- **Port Ghostscript**
Ghostscript is the main interpreter for PS and PDF documents. It's a fundamental tool for Harvey OS.
Source code: https://sourceforge.net/projects/ghostscript/files/

| Level  | Skills         |
| ------ |----------------|
| Mid    | C, Python, ps. |

#### Other:
**Explore disk-based filesystem options**, e.g. a new Venti frontend to replace Fossil or ext4 support.
**Mail system revamp.** Update and document how to set up a mail server, how to read/send mail via Gmail if preferred, etc.


## Your own project ideas

Well, perhaps you have something we didn't think and is interesting and great. Try to show it to us!

## Mentors



| Mentor          | Email                       |
| --------------- |-----------------------------|
| Alvaro Jurado   | elbingmiss@gmail.com        |
| John Floren     | john@jfloren.net            |
| Rafael Fernandez| rafael.fernandez@taisis.com |
| Ron Minnich     | rminnich@gmail.com          |
| Sevki Hasirci   | s@sevki.org                 |


## Harvey OS Summer of Code Application

Please complete the standard Google SoC application and project proposal. Prospective Harvey GSoC students should provide the following information as part of their application.

- Name:
- Email:
- IM/Slack/Skype/other contact:
- Web Page / Blog / Microblog / Portfolio:
- Country/Timezone:
- Normal working hours(UTC):
- School:
- Degree Program:
- Expected graduation date:
- Resume (optional):

Harvey welcomes students from all backgrounds and levels of experience. To be considered for Harvey OS GSoC, we recommend joining the mailing list and/or Slack channel. Introduce yourself and mention that you are a prospective GSoC student. Ask questions and discuss the project that you are considering. Community involvement is a key component of Harvey development. By the time you have submitted your application, you should have downloaded, built and booted Harvey in QEMU, VMware fusion or on real hardware. Please, email your serial output results or a screenshot to the mailing list.

The following information will help Harvey OS match students with mentors and projects.

Please comment on your software experience.
Have you used Plan 9/9front or Harvey?
Have you contributed to an open source project? Which one? What was your experience?
Have you built and run Harvey? Did you have problems?
Did you review and comment on Harvey's code in Gerrit? Which patches?
Did you find and fix a Harvey bug? Did you send a patch to Gerrit? Please provide a link to the Gerrit page.
Please provide an overview of your project (in your own words).
Provide break down of your project in small specific weekly goals. Think about the potential timeline.
How will you accomplish this goal? What is your working style?
Explain what risks or potential problems your project might experience.
What would you expect as a minimum level of success?
Do you have a stretch goal?
What are your other time commitments? Do you have a job, classes, vacations? When and how long?



## Advice on how to apply

Your application should include a complete project proposal. You should document that you have the knowledge and the ability to complete your proposed project. This may require a little research and understanding of Harvey OS prior to sending your application. Mentors are your best resource in flushing out your project ideas and helping with a project timeline. We recommend that you get feedback and recommendations on your proposal before the application deadline.

The Drupal project has a great page on how to write a GSOC application.

- [GSoC Student Guide](http://en.flossmanuals.net/GSoCStudentGuide/)
- [Secrets for GSoC success](http://softwareswirl.blogspot.com/2014/03/my-secret-tip-for-gsoc-success.html)