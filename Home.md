# Telephone autodialler 
is a device or system that can automatically place telephone calls and typically includes features such as the ability to store a list of phone numbers, play a recorded message or series of messages, and provide options for the recipient to interact with the call, such as by pressing a key to hear more information or transfer to a live operator. Autodiallers are often used for mass communication purposes, such as for emergency alerts, political campaigns, or telemarketing. They can also be used in a business setting to automate calls to customers or clients.

## types of autodialers

There are several different types of autodialers, each with their own unique features and capabilities:
- Predictive dialers: These dialers automatically place calls and connect them to a live operator once the recipient answers. They are designed to increase the efficiency of telemarketing campaigns by reducing the amount of time operators spend waiting for someone to answer the phone.
- Preview dialers: These dialers allow operators to view the information about a call before it is connected, allowing them to tailor their pitch to the specific needs and interests of the recipient.
- Power dialers: These dialers automatically place calls and move on to the next call in the list once the recipient hangs up, allowing operators to handle a higher volume of calls in a shorter amount of time. round robin phone line extension select
- Progressive dialers: These dialers automatically place calls and connect them to a live operator once the recipient answers, but they also allow operators to work on other tasks while waiting for a call to be connected.
- Hosted dialers: These dialers are hosted and managed by a third party, and can be accessed remotely by operators using a web browser or app. This allows companies to set up a call center without the need for on-site hardware.

# Warning and compliance 
In Australia, there are strict laws and regulations regarding spam and telemarketing, including the use of autodialers. These regulations apply to both domestic and international enterprises and companies using calls as part of their sales strategy must comply with them. The Do Not Call Registry is a government service that prohibits unsolicited calls and telemarketers and sales representatives must stop all forms of contact with registered individuals within 30 days. The Privacy Act 1988 and the Do Not Call Register Act 2006 also regulate the use of autodialers for telemarketing purposes and telemarketers who use them without consent may face fines of up to AUD 1.8 million for corporations and AUD 360,000 for individuals. It is important for companies using autodialers in Australia to ensure they are following these regulations and obtaining the necessary consent from recipients before making calls. 
- https://en.wikipedia.org/wiki/Auto_dialer
- Spam Act 2003
- Do Not Call Register Act 2006 
- Telecommunications (Telemarketing and Research Calls) Industry Standard 2017
- https://www.acma.gov.au/spam-and-telemarketing



# LX20LYA - voice audio module 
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


# "Dialer"  TE14-pg16 

### **Summary of the Phone Dialer Section**
The **Phone Dialer** project from *Talking Electronics No. 14* describes a **Z80-based telephone dialer** that can store and dial phone numbers using **DTMF (Dual-Tone Multi-Frequency) tones**. 

#### **Key Features**
1. **Stores 30-40 Names and Numbers**  
   - Users can input and save phone numbers along with names.
   - Stored numbers can be quickly retrieved for dialing.

2. **Dialing Facility & Auto Redial**  
   - The dialer generates **DTMF tones** to simulate keypresses on a telephone keypad.
   - It can **automatically redial** a busy number after a set delay.

3. **Three-Stage Program Development**
   - **Stage 1:** Basic program to accept digits from the keyboard and display them.
   - **Stage 2:** Adds function keys (`C` for clear, `E` to indicate end of input).
   - **Stage 3:** Fully functional version that stores numbers in memory and manages dialing.

4. **User Interaction**
   - The user selects an **Index Number (00-36)** to store a contact.
   - After storing a number, pressing `D` initiates dialing.
   - `C` resets memory and allows new entries.
   - `E` marks the end of input and scrolls stored numbers.

5. **DTMF Tone Generation**
   - The program outputs **DTMF tones via a speaker** for dialing.
   - A **pause** is inserted between digits for proper tone recognition.
   - The tones are stored as **lookup table values** and converted into beeps.

6. **Memory Structure**
   - Uses **RAM** (read/write mode) to retain phone numbers.
   - A **display buffer** (0900h - 0A85h) is used to manage screen output.
   - The **scan routine** continuously updates the display.

7. **Potential Enhancements**
   - Includes suggestions for **auto-redial** after a failed attempt.
   - Proposes optimizing the program with more efficient code structures.

### **Conclusion**
This **Z80 phone dialer** is a complete **DTMF tone generator and dialer** with memory storage. It provides a **functional example of how a microprocessor can be used for telephone automation**. Would you like to see the original **assembly code** from the document? 🚀

Yes, the **Phone Dialer** program in *Talking Electronics No. 14* does generate **DTMF tones** using the **Z80 CPU**. It outputs dialing pulses as **beeps** through a speaker, effectively creating DTMF signals. The program includes routines to:
- Convert **stored phone numbers** into tone sequences.
- Produce **timed beeps** corresponding to the digits.
- Implement a **pause** between tones for accurate dialing.

However, it is a **simplified tone-based approach**, not a full DTMF encoder with precise sine-wave synthesis. Would you like me to extract the actual Z80 assembly code for the dialing routine? 🚀

No, the **Z80 phone dialer** program in *Talking Electronics No. 14* does **not generate two tones simultaneously**. It outputs **a single tone at a time** through a speaker, which means it lacks true **DTMF (Dual-Tone Multi-Frequency) generation**.

### **Why Can't It Produce Two Tones at Once?**
1. **DTMF requires simultaneous low and high frequencies** (e.g., 697 Hz & 1209 Hz for the digit "1").
2. **The Z80 lacks built-in sine wave generation** and is limited to simple square wave output.
3. **This program appears to output a series of single-frequency tones**, likely **pulse dialing** rather than **DTMF**.

### **How to Modify It for DTMF**
To generate true **DTMF tones**, you would need:
✅ **Two square wave generators** running at different frequencies.  
✅ A **mixer circuit** to combine them.  
✅ Better still, a **DTMF encoder IC** (e.g., **UM91214** or **MT8870**).  

Would you like a Z80 assembly routine that **simultaneously outputs two frequencies**? 🚀🔊





# TE-Dial-Alarm-2

### **Summary of the Dial Alarm-2 DTMF System**

The **Dial Alarm-2** project is a **microcontroller-based telephone dialer** that uses **DTMF (Dual-Tone Multi-Frequency) signaling** to dial phone numbers and send alarm notifications. It is designed around the **PIC16F628A microcontroller** and has several key functions:

---

### **1. How the System Works**
1. **Triggering the Alarm:**
   - The system is **normally idle** and waiting for a trigger.
   - A **low or high trigger pulse** (from a reed switch, PIR sensor, or other input) starts the alarm sequence.

2. **Dialing a Phone Number:**
   - The microcontroller retrieves **pre-stored phone numbers** from **EEPROM**.
   - It **generates DTMF tones** for each digit and sends them down the phone line.
   - If the **first number is not answered**, the system **tries a second number**.

3. **DTMF Tone Generation:**
   - Each phone digit is encoded as **two simultaneous sine waves** (low and high frequency).
   - The **PIC microcontroller outputs square waves** that are **shaped into sine waves** using an **RC filter**.
   - The shaped **DTMF tones are transmitted** to the telephone line.

4. **Alarm Notification ("Hee Haw" Sound):**
   - Once the call is answered, the system plays a **"Hee Haw" alarm tone** to alert the receiver.
   - This serves as a warning that the alarm has been triggered.

5. **Live Audio Monitoring:**
   - The system **activates a high-gain microphone amplifier**.
   - The recipient can **listen to the room's audio** through the phone line.
   - If the receiver determines it's a false alarm, they can **send a DTMF tone to deactivate the alarm**.

6. **DTMF Tone Detection (Turn Off Feature):**
   - The system **listens for a DTMF tone** from the receiver.
   - If a valid tone is detected, it **shuts down the alarm**.

7. **Redialing Routine:**
   - If no answer is received, the system **redials the same numbers** up to two more times before shutting down.

---

### **2. Key Hardware Components**
- **PIC16F628A Microcontroller:** Handles **DTMF generation**, **alarm logic**, and **phone control**.
- **DTMF Wave-Shaping Circuit:** Converts **square waves into sine waves** for accurate telephone transmission.
- **Optocoupler (4N24):** Used to **interface the microcontroller with the phone line** safely.
- **High-Gain Audio Amplifier:** Captures **room sounds** and transmits them via the phone line.
- **Trigger Inputs:** Accepts **sensor inputs** (e.g., reed switches, PIR motion detectors).
- **EEPROM Storage:** Stores **phone numbers** for dialing.

---

### **3. Software (Firmware) Features**
- Uses **EEPROM to store phone numbers**.
- Implements **timing loops** for precise DTMF tone duration.
- Supports **manual programming of phone numbers** via buttons.
- Contains a **DTMF decoding routine** to listen for deactivation signals.

---

### **4. Can This Be Used for Bus-Controlled DTMF?**
✅ **YES, with modifications.**  
- The **DTMF tones are generated in software**, but the **current implementation is designed for a PIC microcontroller**.
- To **use this with a Z80** and bus control:
  - You would need to **port the firmware** to a Z80-compatible system.
  - Use **external logic or a DTMF chip (MT8880, UM91214, etc.)** to interface with the Z80 **data bus**.

Would you like **help converting this to work with a Z80 system**? 🚀


# How the PIC16F628A generates two simultaneous tones

In the **PIC16F628A microcontroller**, the ability to generate **two simultaneous tones** (needed for **DTMF signals**) comes from the following hardware and software features:

---

### **1. Timer Modules for Precise Frequency Generation**
The **PIC16F628A** includes **multiple timers (TMR0, TMR1, TMR2)** that can be used to generate two separate square waves at different frequencies.

- **TMR0 & TMR1:**  
  - Each timer can be programmed to toggle an output pin at a specific frequency.
  - This allows two different frequencies (one from each timer) to be generated simultaneously.

- **PWM (Pulse-Width Modulation) via CCP1 Module:**  
  - The **Capture/Compare/PWM (CCP1)** module can generate a **variable frequency waveform**.
  - Combined with a second timer, it enables the output of two distinct tones.

---

### **2. Software-Based Wave Mixing**
The microcontroller **mixes** the two square waves using **bitwise OR operations**:
- The two timer-generated waveforms are combined in software.
- The final output is sent to an **RC low-pass filter** to approximate a sine wave.
- This allows **both high and low DTMF tones** to be generated simultaneously.

---

### **3. Wave Shaping with an RC Filter**
Since the **PIC16F628A** produces **square waves**, they need to be **converted to sine waves** for proper DTMF transmission.  
- A simple **RC low-pass filter** smooths the edges of the square waves.
- This results in a waveform that is **closer to a sine wave**.

---

### **4. Interrupt-Based Frequency Control**
- The **DTMF generator code runs using interrupts**.
- An **interrupt service routine (ISR)** toggles output pins at precise intervals.
- This ensures the two required frequencies are **output continuously**.

---

### **5. Example Implementation**
To generate **DTMF tone "1"** (697Hz + 1209Hz), the firmware:
1. **Sets Timer0 for 697 Hz output** (low-frequency tone).
2. **Sets Timer1 for 1209 Hz output** (high-frequency tone).
3. **Combines both square waves** in software.
4. **Outputs the mixed signal to a speaker or telephone line.**

---

### **Can This Be Done on a Z80?**
✅ **Yes, but with modifications.**
- A Z80 alone **cannot generate two simultaneous frequencies** without additional support.
- Possible approaches:
  - Use **two hardware timers** (e.g., **Z80 CTC**) to generate the tones.
  - Use **a DTMF encoder chip (MT8880, UM91214, etc.)** to generate the tones externally.
  - Use **PWM modulation** with an **R-2R DAC** to create the waveform.

Would you like a **Z80 implementation** using software or hardware timers? 🚀🔊

