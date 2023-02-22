
## The Victorian police
"Conversations with Colin Mitchell of “Talking Electronics” magazine fame. This interview took place on the 23rd of Feb 2011 in Melbourne. In the interview, Colin talks about his beginnings with electronics, how he got the idea for the magazine and the books that followed. Colin reveals how he was the first to put a printed circuit board on the front of the magazine and in a famous case, on the front of his series of books entitled “FM Bugs”. The Victorian police bought kits from Colin’s store, including one which could listen in to telephone conversations. This caused a lot of problems for Colin, which landed him a seat in the courts. The Australian WIRELESS TELEGRAPHY ACT 1905 was "repealed" by Act No. 136 of 1983 thanks to Colin's case. Colin off course was shocked and dismayed but continued on selling other kits including the famous TEC-1 computer - A Z80 based project with detailed explanations on how to build and program it." (https://www.youtube.com/watch?v=u5c8FRoYDQw&ab_channel=StateofElectronics)

## John Hardy May 20, 2020
"I'll leave others to discuss the specifics of the demise of TE. 
From my point of view it stopped because the 1980s ended. Most of the electronics magazines consolidated and then folded by the 1990s. There was a new wave of computer and gaming magazines by then but the electronics magazines which were created to service a market of radio & hifi enthusiasts and TV service repairmen began to fade as a demographic. Electronics Australia, Electronics Today "International", two giants that always dwarfed TE (and resented it greatly) folded. TE's readership tended to split into hardware types and software types and moved into their own circles. "Electronics" was no longer the great binding topic, there were by then too many specialisations. Australian manufacturing (like the British) fizzled out as well as things became more uniform and standardised around IBM's PC (hell even Commodore and Atari vanished).
Then the web happened and also the open source software revolution which cut out the ability to sell information. From my point of view 1980s was a transitionary period from when information was still scarce and hard to obtain. By the mid-1990s, the great information firehose of the internet was everwhere and people are no longer starved of information but drowning in it.
Thankfully however, the internet also saved this stuff from complete obscurity and has given it some renewed exposure. Things that I thought had been lost forever, were scattered or locked away in private collections are now being shared and new things are being built. In the case of the TEC-1, I doubt we would be talking much about it today if it wasn't for the work of Ben Grimmett who got a new TEC-1 board out there and being made. Also thanks to the preservation work of Alan Laughton who collected together so much endangered software from that period. 
And this group of course which has the combination of nostalgic early readers of TE who remember when it was great combined with the next generation of creators and makers who bring a completely new angle to all of this."







## A telephone autodialler 
is a device or system that can automatically place telephone calls and typically includes features such as the ability to store a list of phone numbers, play a recorded message or series of messages, and provide options for the recipient to interact with the call, such as by pressing a key to hear more information or transfer to a live operator. Autodiallers are often used for mass communication purposes, such as for emergency alerts, political campaigns, or telemarketing. They can also be used in a business setting to automate calls to customers or clients.


## Warning and compliance 
In Australia, there are strict laws and regulations regarding spam and telemarketing, including the use of autodialers. These regulations apply to both domestic and international enterprises and companies using calls as part of their sales strategy must comply with them. The Do Not Call Registry is a government service that prohibits unsolicited calls and telemarketers and sales representatives must stop all forms of contact with registered individuals within 30 days. The Privacy Act 1988 and the Do Not Call Register Act 2006 also regulate the use of autodialers for telemarketing purposes and telemarketers who use them without consent may face fines of up to AUD 1.8 million for corporations and AUD 360,000 for individuals. It is important for companies using autodialers in Australia to ensure they are following these regulations and obtaining the necessary consent from recipients before making calls. 
- https://en.wikipedia.org/wiki/Auto_dialer
- Spam Act 2003
- Do Not Call Register Act 2006 
- Telecommunications (Telemarketing and Research Calls) Industry Standard 2017
- https://www.acma.gov.au/spam-and-telemarketing

## There are several different types of autodialers, each with their own unique features and capabilities:
- Predictive dialers: These dialers automatically place calls and connect them to a live operator once the recipient answers. They are designed to increase the efficiency of telemarketing campaigns by reducing the amount of time operators spend waiting for someone to answer the phone.
- Preview dialers: These dialers allow operators to view the information about a call before it is connected, allowing them to tailor their pitch to the specific needs and interests of the recipient.
- Power dialers: These dialers automatically place calls and move on to the next call in the list once the recipient hangs up, allowing operators to handle a higher volume of calls in a shorter amount of time. round robin phone line extension select
- Progressive dialers: These dialers automatically place calls and connect them to a live operator once the recipient answers, but they also allow operators to work on other tasks while waiting for a call to be connected.
- Hosted dialers: These dialers are hosted and managed by a third party, and can be accessed remotely by operators using a web browser or app. This allows companies to set up a call center without the need for on-site hardware.

## LX20LYA - voice audio module 
the voice audio module can record an audio message via a microphone and its subsequent playback into a loudspeaker or phone line. 
The message length is a 
- maximum of 20s, at a sampling frequency of 3.2 kHz. 
- can be set using the R0SC resistor. 
- best recording quality is 8kHz when sampling, recording length is 8s. 

We need to add 
- a electret microphone, 
- loudspeaker, 
- button and or switch control, 
- resistors, capacitors and LED 
for signaling the recording status. 

The power supply is 
- 2.7V ~ 4.7V, ok from batteries, ie 3 AAA's or button cells.

![](https://github.com/SteveJustin1963/tec-AT5000/blob/master/docs/vmc1.png)

## Iterate
- learn how dtmf is done 
  - on the pic chip
  - on the z80, 
  - in the monitor code; makes tones a well as some games. 
  - generating it and detecting it are two diff things.
- dialin with a mobile phone (or radio) then send dtmf that is deocoded for control



 
## Ref
- http://www.talkingelectronics.com/projects/Elektor/Dial%20Alarm-2/DialAlarm-2.html
- pg16  https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/talking_electronics_14.pdf
- https://www.youtube.com/watch?v=9rh50BSv_CE

![](https://github.com/SteveJustin1963/tec-AT5000/blob/master/pics/feds.png)
