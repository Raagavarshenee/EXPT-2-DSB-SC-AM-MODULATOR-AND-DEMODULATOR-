# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation.

CODE:
clc;
clear;
close;
Em=15;
Ec=30;
fm=100;
fc=1000;
t=0.1;
dt=0.00001;
time=0:dt:t;
m=Em*cos(2*%pi*fm*time);
c=Ec*cos(2*%pi*fc*time);
dsbsc=m.*c;
subplot(3,1,1);
plot(time,m);
xtitle("Message Signal","Time (s)","Amplitude");
subplot(3,1,2);
plot(time,c);
xtitle("Carrier Signal","Time (s)","Amplitude");
subplot(3,1,3);
plot(time,dsbsc);
xtitle("DSB-SC Modulated Signal","Time (s)","Amplitude");

# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION
<img width="1049" height="1600" alt="WhatsApp Image 2026-12-29 at 6 07 43 PM" src="https://github.com/user-attachments/assets/d4d85796-b865-46f8-992b-c461af070d7f" />



# CALCULATION
<img width="1558" height="1600" alt="WhatsApp Image 2026-12-29 at 6 53 40 PM" src="https://github.com/user-attachments/assets/f12f8c94-9dca-46aa-a12b-6f694f7a2c91" />
<img width="815" height="1599" alt="WhatsApp Image 2026-12-29 at 6 53 41 PM" src="https://github.com/user-attachments/assets/1aa3fe2f-abe5-407c-9bb0-20a935bd8aeb" />




# MODEL GRAPH
<img width="1599" height="899" alt="WhatsApp Image 2026-12-29 at 6 53 41 PM (1)" src="https://github.com/user-attachments/assets/e7d27bf5-56a9-4106-b3a3-7a12df74d5a3" />
MARK SPLIT-UP:
<img width="1599" height="899" alt="WhatsApp Image 2026-12-30 at 2 29 35 PM" src="https://github.com/user-attachments/assets/b6d2b23b-8598-444a-95ab-adce346ea7f9" />



# RESULT
Thus, the DSB-SC modulated signal was successfully generated using scilab.

