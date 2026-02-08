Welcome to the CS690-GuestManager wiki!

## Assigned Scenario

### A Day in the Life of Olivia

**Morning**

Olivia sits down with a cup of tea and her notebook, ready to finalize the guest list for her upcoming party. She flips through her notes, realizing she’s written the names down in three different places. “Who did I invite again?” she wonders.


**Late Morning**

At work, Olivia texts her friend Sarah to confirm if she’s bringing a plus-one. Sarah replies, “Yes! My cousin is coming, too.” Olivia quickly jots that down in her notebook but worries she’ll lose track of it again.


**Lunch**

Over lunch, Olivia overhears a coworker talking about planning their wedding. “I kept track of RSVPs, plus-ones, and dietary preferences all in one place,” they say. Olivia nods, thinking that would be helpful for her party, too.

She tries to remember if her cousin is vegetarian or if it’s her coworker’s partner. “I’ll check my messages later,” she mutters, already feeling overwhelmed.


**Afternoon**

After work, Olivia heads to the store to start planning the menu. She realizes she still doesn’t know how many people are coming. “Do I need snacks for 10 or 20?” she wonders aloud.


**Evening**

Back home, Olivia looks at her scattered notes again. Some guests confirmed, some didn’t, and others are still pending. She sighs, thinking, “I wish I had a way to track all of this in one place.”



## Requirements

**Business requirement** 

Provide a central console interface for the guest host to manage guest invites, tracking RSVP status, record guest details such as +1 and dietary restrictions/choices, which will ensure accurate event planning and eliminate lost data.

**Use Cases**
* UC01 Manage Guest List
* UC02 Track RSVP status
* UC03 Individual or +1
* UC04 Dietary
* UC05 Reporting(Event Summary of above)

**Functional Requirements**

* UC01 Manage Guest List
  * FR01: Add Guest
     * Priority: High
  * FR02: Remove Guest		
     * Priority: Med
	
* UC02 Track RSVP status
  * FR03:  RSVP Status		
     * Priority: High
  * FR04: View RSVP Status	
     * Priority: High
	
* UC03 Individual or +1
  * FR05: Assign plus-one
     * Priority: Medium
  * FR06: Link plus-one and accept dietary needs
     * Priority: Low 
     * Doesn’t need to be individually manageable, but needs to increment guest count, dietary count

* UC04 Dietary
  * FR07: Record Dietary Restrictions/choice
     * Priority: Medium
  * FR08: View dietary notes
     * Priority Medium

* UC05 Reporting(Event Summary of above)
  * FR09: Track headcount(including plus-ones)
     * Priority: High
  * FR10: Diet needs tracking
     * Priority: LOw


**Non-Functional Requirements:**
* NFR01: Data Persistence
  * Priority: High


**Constraints**

* UI: should be console based 
* Tech Stack: .NET 10

