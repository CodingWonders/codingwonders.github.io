---
date: 2026-12-17
categories:
  - General
  - Stories
  - IT
---


# The Case of the Old Windows System

Virtualizing an old machine for... nothing really; but a really fun experience nonetheless.

<!-- more -->

Before beginning this story, I would like to point out why I want to begin writing these stories. I have been working in IT for a while now, and I have seen many things that I think are worth sharing. From these things, you can learn things you had never learned before, whether it will help you in your career or not. I hope you enjoy these as much as I enjoyed writing them and experiencing the events.

Now, to keep the privacy of the people and entities involved, I will not disclose any names or companies. I will only refer to them using more generic terms. I hope you understand.

## The Case

The story involves a tomato processing plant. As with any industrial environment, there were (and still are) old systems mostly used for automating and controlling PLCs. However, the story doesn't begin on-site, but rather at the shop.

In a specific area of the shop, there was a pile of machines that I didn't really know why they were there (I was newer to the company in those days). So, I asked one of my colleagues about one of them in question (an early-2000s HP computer), and he told me what they wanted to do with it.

They wanted to virtualize it. The reason was that the machine was old, and they wanted to keep it running for as long as possible. However, they didn't want to keep it running on physical hardware, as that would be a hassle to maintain. They had tried to virtualize it before, but they had failed during the imaging part, as they tried used Clonezilla to no avail, as it always froze.

This would be a perfect opportunity for trying this one more time. And so, the story begins.

## Attempting to image the system

Before doing anything, we wanted to know what we were dealing with. So, we booted the system. Me and my colleague made a bet as to what it ran. I bet it was Windows XP, and he bet it was Windows 98. Neither of us were right, as it was Windows 2000. The system was running fine, but we didn't want to keep it on for too long, as it was old and we didn't want to risk damaging it. However, it never turned off, as it was stuck saving profile settings. So, we forced it to shut down (probably not the best idea, but we didn't have much choice). Now, the cloning phase.

Firstly, we tried Clonezilla again, but it froze again. That was where they had given up, but I wasn't going to give up. Thus, we tried something else.

My plan was to use a Windows Preinstallation Environment and [disk2vhd](https://docs.microsoft.com/en-us/sysinternals/downloads/disk2vhd), a Sysinternals tool.

First, I tried WinPE 3.0, from the Windows 7 days. Since it was a Pentium 4 system, I knew it would work. However, it didn't, because I didn't realize I had used the 64-bit version on a 32-bit system until later. But oh well.

Then, I tried a much older WinPE: 1.2, from the XP days. Rufus didn't like it. And, I ran out of time to finish flasing WinPE 1.6. But, I kept digging, and I thought about Hiren's BootCD. I downloaded it, and I was able to boot into its Mini Windows XP environment.

Did disk2vhd work? No. It required some API functions from Windows Vista and later. But, I found *and* used something else in the MiniXP environment: *Seagate DiscWizard*. Basically, a manufacturer-branded version of Acronis True Image that claims to only work with Seagate and Maxtor drives (Seagate bought Maxtor in 2006), though it worked with drives from any manufacturer. We now had an image stored on an external hard drive. The next step was to virtualize it.

That was when my laptop came in. It would be the machine that would prepare the virtualized system for the final machine. I struggled to apply that image to the virtual disk, as the MiniXP environment didn't detect the external hard drive from within VMware. But, eventually, I came up with a clever plan: create a VHD onto which I would copy the image file, and convert it to VMDK using `vboxmanage` ([*RIP, VirtualBox*](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End)). It finally worked and deployed the system. That's when the problems began, however.

## Two issues

The VM did boot up. Was it usable? **Hell no,** up to the point where it wouldn't log on:

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/GINA_ERROR.png">
</p>

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/GINASimul.png">
</p>

*Manual simulation (the dialog resource 400 is in winlogon)*

[GINA](https://en.wikipedia.org/wiki/Graphical_identification_and_authentication) (*Graphical Identification and Authentication*) was used on NT 5.x and earlier to provide logon functionality, and it was customizable. You were most likely to see that error with a custom GINA DLL. The problem was that this happened with the standard GINA, so that meant one of the following:

- The GINA was corrupted,
- A component used by GINA was corrupted, or
- Both of the above

Before checking again, I decided to boot back into the MiniXP environment to get more information about the system. Looking at its Registry values for update versions I found out that it had Service Pack 3. While I have a ISO file for Windows 2000 from which I could grab files to repair the possibly corrupted ones, it was not for this specific installation (I had a Service Pack 4 ISO). So, I had to download a SP3 ISO before going any further. And thank God I did, because I found out another issue.

It turned out that, without the Hiren's BootCD inserted, it would not boot. DiscWizard had imaged the system without copying the MBR and the boot sector, so the CD was required to boot the system (as it could find NTLDR). It was a quick fix however. Boot into the Recovery Console, run `fixmbr` and `fixboot`, and the machine now booted on its own.

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/W2KSETUP.png">
</p>

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/RecConsole_FIXMBR.png">
</p>

*FIXMBR was eventually run, so ignore that I pressed N on this screenshot.*

Amazingly, the GINA error was also gone.

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/GINA_SUCCESS.png">
</p>

So I thought I had fixed both issues at once. I was half right. While I had fixed the boot issues, the GINA issue would still rear its ugly head. I realized that this error was sporadic. On every third boot, it would work fine. Every other time it would fail. I came to realize that the next day, after leaving that VM off overnight.

## When even reinstalling doesn't solve your problems

The next day, after having realized I hadn't fixed the GINA, I decided to research online. The questions people online asked about that error could be answered by looking at corrupt dependencies in GINA, but they seemed alright (I had used Dependency Walker on the MiniXP environment for this). Even with that, I decided to replace the files involved with the ones from the SP3 ISO through the Recovery Console:

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/RecConsole_REPLACE1.png">
</p>

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/RecConsole_REPLACE2.png">
</p>

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/RecConsole_REPLACE3.png">
</p>

*Notice how the recovery console, when copying files from distribution media, automatically expands the files.*

Nothing. And even worse, it seemed that my chances to get GINA running were getting slimmer. I knew that, if I screwed something up, GINA would be permanently broken. Not that I had that sole chance with the entire VM, as I could just reimage it, but it was the absolute last of my options.

I decided to perform a repair installation. Basically, trick Windows into believing it's upgrading itself, which would reinstall all system files without touching user data.

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/W2KRepair.png">
</p>

At first it seemed to be way more stable than previously. I tested rebooting a couple of times, and it seemed to work fine. So, I decided to add VMware Tools to the system and, generally, prepare it for the final system. Then, I turned off the VM for a bit.

After turning it back on, I was greeted with the GINA error again. When the GINA worked and let me log in, I thought of something. The system was running SP3. What if upgrading it to SP4 would fix the issue? I downloaded the SP4 update and installed it. And it finally fixed the GINA error once and for all.

<p align="center">
    <img src="https://codingwonders.github.io/pictures/ITStory1/GINA_UPDATED.png">
</p>

*The updated GINA. Such a stupid bastard this little component was.*

I exported the VM as a OVA file to put it on the final machine. It worked there as well. But, the story is well not over.

**UPDATE FROM 12/22/2026:** the GINA error is a known issue in SP3, after some *unrelated* work yielded the GINA issue again ([KB329316](https://legacyupdate.net/kb/article/329316/error-message-user-interface-failure-the-logon-user-interface-dll-msgina.dll-failed-to-load)). I could have fixed MPR, but SP4 it was. Either way, it works.

## On-site

Since, like all industrial environments, the machine communicated with PLCs over a serial connection, my colleague and I had to add a serial card on the computer. The H610M motherboard had an easy-to-reach connector on which we could connect the serial card. VMware even supported emulating a serial port, so we deemed it good to go and packed it. The story continues a couple of weeks later, when we finally got to the site. Not just to prepare that system, but also to perform general computer inventory.

The weekend before, I wrote the inventory scripts in 2 forms: Batch and PowerShell. You can find the PowerShell version of **SYSINV** on [my script repository](https://github.com/CodingWonders/MyScripts).

The first thing we needed to do was to get the system set up. We did get it set up and the VM behaved appropriately. However, the most critical thing it had to do, communicate via the serial connection, didn't want to work. I had taken my laptop with me if we needed it, and boy did we need it.

The old machine used a serial card manufactured by [Applicom](https://www.applicom.net/), and the VM still had drivers for the Applicom hardware. However, given that that serial card was old and the target system ran Windows 11, the VM would not receive any communications at all. The serial card was so old it had a 486. Anyways, after several troubleshooting attempts, including one where we grabbed the drivers from a neighboring Server 2003 system with the Applicom drivers installed, we gave up on it and continued with the inventory.

The inventory script was really effective at grabbing the information we needed. However, there was one strange case. The inventory script was stored on my USB flash drive. On all the systems on which we had performed the inventory thus far, it worked perfectly. However, on one (*quite modern!*) system, plugging it caused the system to forcefully shut down. It never turned on, thanks to a recurring "overcurrent" error. Troubleshooting attempts on that machine failed, and we deemed it a lost cause. The remaining systems worked fine, however, so maybe that one system was a dud. Who knows...

## Back to the... past?

Weeks after performing the inventory, my colleague and I began thinking about other ways to achieve what we wanted. We had brought that final system back to the shop because it didn't serve any purpose. We weren't really worried as we were months away from the beginning of the campaign, so we had time to think.

We hatched 2 plans as to how we could proceed:

- Use a *relatively* modern system on which we would put Windows 2000, or
- Use the same HP computer with some upgraded components

I was a bit against the former plan, for technical reasons. It would be likely that that system would have SATA connectors. That instantly rules out any Windows 2000 support, as native SATA support didn't become a thing until (later) XP versions and Windows Vista. Even with a custom SATA disk controller driver, it would not have drivers for anything else.

At first, we decided to go with the first plan, with an IDE drive. However, there was another problem. While we have lots of hard drives, the majority of them are SATA drives. Looking online for IDE hard drives is quite the struggle, more so if you *try to* find new drives (if you find them they will most likely be already used, or dead). Rather than looking on our drive collection for any IDE candidates, we decided to buy a cheap bi-directional SATA to IDE adapter.

However, that didn't work either, as the relatively modern computer didn't detect the IDE hard drive nor the adapter. So, the only recourse was to keep using the HP computer and a different IDE drive. The system, reimaged with my prepared installation, ran with no problems and was taken back to the plant. Everything just worked, and so it kept being used to communicate with the PLCs.

## Not over yet

A month later, a problem arose with the computer. It failed to start a service:

```
wwlogsvc.exe has generated errors and will be closed by
Windows. You will need to restart the program.

An error log is being created.
```

`wwlogsvc` is the executable associated to the Wonderware Logger Service. The plant was using their software and, without that service running, it would not start.

The clue resided in the last part of that error message. This meant that the system had logged that error in the Event log. We checked and the problem became extremely simple all of a sudden:

```
Event Properties

Date: 03/04/2099                 Source: Service Control Manager
Time: 3:39                       Category: None
Type: Error                      Event ID: 7031
User: N/A
Computer: <redacted>

Description:
The Wonderware Logger service terminated unexpectedly. It has done
this 15 time(s). The following corrective action will be taken in 0
milliseconds: No action.
```

Eagle-eyed readers will see the date. The system was set to 2099. This was a clear indication that the CMOS battery in that computer had died. Quick replacement and date change, and it started working again. That computer didn't have problems ever since.

As a BONUS, some time later one of the panel PCs of that plant had stopped working. It was an old Siemens computer with... NT 4.0 Workstation. We called that one a loss as we couldn't get that one running and finding parts for it was nearly impossible.

## THE END

I hope you liked this story as much as I enjoyed writing it and explaining my findings here. I think that this is a good way to end the year. I will make more of these stories, but at random, when I find challenging topics to talk about.

**See you in the next one!** DISMTools 0.9 Preview 4 will be released this Saturday and contains really cool features, *including NTLite interoperability*. Stay tuned!