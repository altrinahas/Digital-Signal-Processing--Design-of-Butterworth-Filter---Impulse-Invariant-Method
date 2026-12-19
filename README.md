# Digital-Signal-Processing--Design-of-Butterworth-Filter---Impulse-Invariant-Method
## AIM:
To design of 2nd order Low Pass Butterworth Filter using using Impulse Invariant Transformation 
## SOFTWARE REQUIRED: 
MAT LAB R2012
## ALGORITHM:
Step 1: Open MAT LAB. Write the program. 

Step 2: Read the values of Ap,As,Pass band frequency,Stop band frequency.

Step 3: Initialise some conditions find out the order (N) value.

Step 4: Find out the transfer function of the filter and magnitude of that filter. 

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title. 

Step 6: Terminate the program.

## PROGRAM:
```

clc
clear all
close all

Ap=input('enter the value of Ap');
As=input('enter the value of As');
wp=input('enter the PB frequency');
ws=input('enter the SB frequency');
T=input('enter the value of time');

omega_p=wp/T
omega_s=ws/T

alpha_p=-20*log10(Ap)
alpha_s=-20*log10(As)

[N wc]=buttord(omega_p,omega_s,alpha_p,alpha_s,'s')

[num den]=butter(N,1,'s');
display('normalised transfer function');
hs=tf(num,den)

[num1 den1]=butter(N,wc,'s');
display('unnormalised transfer function');
hs1=tf(num1,den1)

[numz denz]=impinvar(num1,den1,1/T);
hz=tf(numz,denz,T)

display('digital transfer function');

w=0:pi/16:pi;
y=freqz(numz,denz,w);

y1=abs(y);
plot(w,y1);
xlabel('frequency');
ylabel('magnitude');
title('magnitude response butterworth LPF');


```
## OUTPUT:
<img width="562" height="506" alt="dsp_exp_7" src="https://github.com/user-attachments/assets/075f5b11-4f59-4574-a5ed-bf2681e8fce9" />

## RESULT:
<img width="1156" height="867" alt="WhatsApp Image 2026-12-19 at 11 11 49 AM" src="https://github.com/user-attachments/assets/96e421e6-35a2-4405-82ea-576f33aaf8bf" />
