## Backstory
I started working on the au Dual-SIM project around the middle of May, 2026. The idea, however, came way earlier (back in 2024 or something).

I chose C8051F300 MCU just because it's the most common one being used on SIM interposers for garakei. I bought some chips, a C2 programmer and a FX2 development board (for logic analysis), and designed my first revision of au Dual-SIM Test Board.

I didn't know how to start at first, so I thought maybe I could dump other SIM interposers' firmware for reference. Turned out all the SIM interposers I had had been locked (why not, of course), I wasn't able to get any data with my C2 programmer. Also there were some yellow SIM interposers which used "F300A" chip, turned out these weren't C8051F at all, just fake or misleading silkscreen I guess. I also had some update files for SIM interposers, but these were encrypted, and were decrypted by the chip itself, so no go (these have now been successfully decrypted by me and [Yuu](https://github.com/saga0324), he's also the developer of the original [auRokku](https://github.com/saga0324/auRokku) tool).

So I had to implement from scratch, without reference. I captured some communications between au garakei and au IC Card with [PulseView](https://sigrok.org/wiki/PulseView) and [sigrok_iso7816](https://github.com/WN3DL/sigrok_iso7816). With AI's help and my debugging and testing, I managed to get the phone to read the card through the MCU with the passthrough firmware late at night on 1st of June.

With the success of the passthrough firmware, I started working on the concept (Dual-SIM) very quickly, soon got the first revision of au Dual-SIM firmware to work successfully the next day. Since GSM no longer exists in my area, I tested with Osmocom 001 01 first, and it did seem to work, I just had to find somewhere to test with a real GSM BTS.
> **Note:** Any RF testing using Osmocom must comply with local radio regulations. Perform tests only inside an RF-shielded enclosure or via a conducted setup, do not transmit over the air without authorization.

<p align="center">
    <img src="assets/K011.jpg" width="240" alt="Test Setup">
</p>

I took my phones and the test board to somewhere that still had GSM on June 10. They connected to the GSM BTS successfully, but none of the au garakei or my main phone would make calls, so I wasn't sure if it was my problem or the BTS' problem. After a few weeks, I got another chance to test it out. I went to a different BTS coverage area, though the signal strength was not very good, I was still able to make calls after dozens of trials, not very stable.

After some time, I decided to send my test setup to one of my friends who still had GSM in his area to test it out again, it did make calls but it was still kinda unstable. After I got the setup back, the reason was clear: the FPC contacts were severely worn due to me excessively inserting and removing.
<p align="center">
    <img src="assets/Worn_FPC.jpg" width="360" alt="Worn FPC">
</p>

With some more testing and fine-tuning, the au Dual-SIM firmware and hardware were mostly done, version 0.6 of both firmware and hardware were finished in early July. And I made a bootloader for it for ease of updating firmware.

---
Later on in September, I realized that it was actually possible to fit all au IC Card's files in this MCU. At first, I thought it was impossible because the files were too big, turned out that some of them were just empty files, and others (like 6FE9) have large empty portions. So I started working on the new UnDual-SIM project.

I picked one kind of au IC Card, and gathered all the files read by different phones with my logic analyzer. Then parsed them with my script to get the files' data. By researching them and comparing different cards, I replaced sensitive data with sanitized data (such as 09012345678).

After some more back-and-forth debugging with AI, I got it working and was able to make calls in early October.
<p align="center">
    <img src="assets/S006_Test.jpg" width="360" alt="S006 Test">
</p>

After successfully testing UnDual-SIM firmware with au Dual-SIM Test Board, I quickly designed the FPC, and its companion PCBs. I used 2.54mm pin headers and two PCBs for making dimples, with 4 screws and some nuts to align and press the headers into the FPC (3D printing or metal CNC would be a much better idea).
<p align="center">
    <img src="assets/Probe_and_Dimple_Board.jpg" width="360" alt="Probe and Dimple Board">
</p>

I also made another PCB for flashing or updating the firmware. I cut a bit of a SIM card holder to fit in a pogo pin I had around for the TP.
<table align="center">
  <tr>
    <td align="center">
      <img src="assets/Update_and_Test_Board_1.jpg" width="360" alt="Update and Test Board" />
    </td>
    <td align="center">
      <img src="assets/Update_and_Test_Board_2.jpg" width="360" alt="Update and Test Board" />
    </td>
  </tr>
</table>
