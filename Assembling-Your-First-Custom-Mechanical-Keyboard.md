## Table of Contents
1. [Introduction](#introduction "Jump to Introduction")
2. [Unboxing the Keyboard Kit](#unboxing-the-keyboard-kit "Jump to Unboxing the Keyboard Kit")
3. [Assembling the PCBA](#assembling-the-pcba "Jump to Assembling the PCBA")
4. [Preparing the Bottom Case](#preparing-the-bottom-case "Jump to Preparing the Bottom Case")
5. [Preparing the Top Case](#preparing-the-top-case "Jump to Preparing the Top Case")
6. [Mounting the PCBA to the Case](#mounting-the-pcba-to-the-case "Mounting the PCBA to the Case")
7. [Putting the Case Together](#putting-the-case-together "Jump to Putting the Case Together")
8. [Mounting Keycaps](#mounting-keycaps "Jump to Mounting Keycaps")
9. [Testing page](https://github.com/iomagine/Technical-Writing-Portfolio/wiki/Testing-page#the-section "Test this")

---
## Introduction

This guide covers all the main steps in the assembly of a *custom mechanical keyboard*. It is primarily intended for beginners who will be working with a custom kit for the first time. It is not meant to be a replacement for the instructions included with the kit itself, but rather an additional reference in scenarios where those instructions are written for more advanced users.

### What is a custom mechanical keyboard?

A custom mechanical keyboard is a mechanical keyboard that is meant to be built by its user and tailored to his or her personal preferences. Unlike pre-built keyboards produced by OEMs, custom mechanical keyboards are often sold as kits that either come completely unbuilt or can easily be disassembled and rebuilt by their users. Some custom kits can be bought in stock from online vendors, like [KBDfans][kbd], [NovelKeys_][nk], and [The Key Company][tkc], but majority of the kits developed by independent designers are limited-run offerings sold via group buy.

Because custom mechanical keyboards can vary in material, design, and construction, there will inevitably be differences in how each one is supposed to be built. This guide will cover the most general approach to building a custom mechanical keyboard.  

[nk]: https://novelkeys.com/ "novelkeys.com"
[kbd]: https://kbdfans.com/ "kbdfans.com"
[tkc]: https://thekey.company/ "thekey.company"

---
## Unboxing the Keyboard Kit

After you receive your custom mechanical keyboard kit, the first thing you need to do is unbox it. This will involve both taking each part out of its physical packaging and making sure everything is ready for use during the assembly.

The recommended steps for unboxing your kit are:

1. [Prepare a suitable area to lay out the parts and assemble your keyboard.](#preparing-your-work-area "More details")
2. [Check that there are no missing parts or accessories in your kit.](#checking-for-missing-parts "More details")
3. [Inspect each piece for flaws out of the box.](#inspecting-parts-for-flaws "More details")
4. [Confirm that the PCB is fully working.](#testing-the-pcb "More details")

While you can opt to just take parts out of the packaging during assembly, taking these extra steps will help you avoid issues later on.

### Preparing your work area

When unboxing a custom kit, it is usually a good idea to clear a space where you can lay all the components out. This will make it easier to [verify that there are no missing parts](#checking-for-missing-parts "Jump to section") and [check the individual pieces for defects or damage](#inspecting-parts-for-flaws"Jump to section"). 

Here are a few additional steps you may want to take to prepare for unboxing and/or assembly:

 - Get set up in front of or near your computer to make it easier to refer to resources online.
 - Lay down a desk pad or work mat to avoid damaging the keyboard parts and your desk.
 - Set out the tools you will need.

Many custom kits come with all the basic tools you will need for the project. If you plan to further modify your keyboard, however, you will likely need additional tools. Many people also prefer to use their own tools over those that come with the kit.

These are some of the tools you may need to build and/or modify your custom mechanical keyboard:

 - A set of precision screwdrivers
 - A pair Tweezers (plastic-tipped, if possible)
 - A box cutter or craft knife
 - A small brush and a small amount of thick, plastic-safe grease (if you plan to [lube your stabilizers](#lubing-assembling-and-mounting-the-stabilizers "Jump to section"))
 - A switch puller (also called IC extractors)
 - A keycap puller

Once you have prepared your work area and have all your tools laid out, you can start taking parts out of the packaging.

### Checking for missing parts

As part of the unboxing process, you should verify that your custom kit has no missing parts as you unbox it.

Check each piece you take out of the packaging against the list of parts that should be included. Most custom kits will have this list as part of the documentation in the box. If you would rather use a digital list, your vendor should also have a copy of the kit's inclusions as part of the product listing.

To give you a general idea of what you may receive, the following table lists the typical contents of a custom mechanical keyboard kit as well as additional details about each part:

  | Part | Description | Required? | Always Included? | Additional Notes |
  | :--- | :--- | :--- | :--- | :--- |
  | Bottom case | The bottom half of the keyboard case | Yes | Yes | Sometimes comprises the entirety of the keyboard case |
  | Top case | The top half of the keyboard case | Based on design | No | Some keyboard cases do not have a top half |
  | Plate | Positioning plate for switches | No | Yes | Some kits come with multiple plates in different materials |
  | PCB | Holds all of the keyboard's circuitry | Yes | No | Some custom kits require users to source a PCB elsewhere |
  | Daughterboard | A smaller PCB that typically holds the keyboard's USB port | Based on design | No | Daughterboards allow for more flexibility in the USB port's position | 
  | Screws, standoffs, and other mounting accessories | Used to hold various parts of the keyboard together | Yes | Yes | Certain kits allow for some of these parts to be left out |
  | Stabilizers | Mounted to the PCB to support both ends of longer keys | No | No | Many smaller keyboards do not have any keys that require stabilizers | 
  | Switches | Mechanical switches that send keystrokes via the PCB when pressed | Yes | No | Switches are usually only included in themed keyboards and pre-assembled kits |
  | *Modding* accessories | Optional parts for modification or customization | No | No | Examples include dampening material, foam sheets or pads, badges for the top case, and weights for the bottom case

If you find that there are parts missing from your kit, note them down and reach out to your vendor. If everything is accounted for, you can move on to [checking each part for issues](#inspecting-parts-for-flaws"Jump to section") or [testing your PCB](#testing-the-PCB "Jump to section").

### Inspecting parts for flaws

After unboxing the contents of your custom kit, the next step is to check the parts you received for any flaws.

The parts of your custom kit can arrive with defects or damage for a variety of reasons. Some of the issues you may encounter are:

- Cosmetic imperfections on the bottom and/or top case, such as marks, scratches, and discoloration
- Excessive warping, cracks, or breaks in any plastic sections or parts
- Parts not fitting together as they should due to improper manufacturaing tolerances
- Loose or missing PCB components
- [Faulty PCBs](#testing-the-PCB "Jump to section")

If you find anything wrong with the parts you received, contact your vendor to ask about your options. Note that some flaws, especially those that are purely cosmetic, might fall under the vendor or manufacturer's acceptable quality standards, in which case you may not be eligible for a refund or replacement.

After checking for physical defects or damage, you should be ready to move on to the next step.

### Testing the PCB

Testing the 

To test your PCB:

1.  Open [KeyboardTester.com](https://www.keyboardtester.com/  "keyboardtester.com") (or any other site or tool with similar functionality).
2. Plug in your PCB.
3. Use a pair of tweezers to bridge the pads or contacts for each switch. If you do not have tweezers, you can use a paperclip that has been bent into the appropriate shape.

---
## Assembling the PCBA
### Determining whether your PCB is soldered or hotswap
### Lubing, assembling, and mounting the stabilizers
### Affixing the plate to the PCB
### Adding switches to the PCBA
---
## Preparing the Bottom Case
### Attaching bump-on feet
### Mounting internal/external pieces
### Attaching the daughterboard 
### Affixing standoffs, gaskets, and/or other mounting pieces
### Adding dampening material
---
## Preparing the Top Case
### Mounting internal/external pieces
### Affixing standoffs, gaskets, and/or other mounting pieces
---
## Mounting the PCBA to the Case
### Determining the mounting style of your keyboard
### Locating the mounting points
### Mounting the PCB
---
## Putting the Case Together
---
## Mounting Keycaps



