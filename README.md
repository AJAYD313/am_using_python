# AM-using-Python
# Aim
To implement and analyze amplitude modulation (AM) using Python's NumPy and Matplotlib libraries.

# Apparatus Required
Software: Python with NumPy and Matplotlib libraries
Hardware: Personal Computer
Theory
Amplitude Modulation (AM) is a technique used in electronic communication, primarily for transmitting information via a radio carrier wave. The general form of an FM signal is:

# Algorithm
Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
Generate Time Axis: Create a time vector for the signal duration.
Generate Message Signal: Define the message signal as a cosine wave.
Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
Generate AM Signal: Apply the AM modulation formula to obtain the modulated signal.
Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.
# Program
import numpy as np
import matplotlib.pyplot as plt

fm=10
fc=100
Am=1
Ac=1
t=np.linspace(0,1,5000)

m=Am*np.sin(2*np.pi*fm*t)
c=Ac*np.sin(2*np.pi*fc*t)
am=Ac*(1+0.5*m)*np.sin(2*np.pi*fc*t)

plt.figure(figsize=(10,8))
plt.subplot(3,1,1)
plt.plot(t,m)
plt.title("Message Signal")

plt.subplot(3,1,2)
plt.plot(t,c)
plt.title("Carrier Signal")

plt.subplot(3,1,3)
plt.plot(t,am)
plt.title("AM Signal")

plt.tight_layout()
plt.show()

# Output waveform

<img width="989" height="790" alt="am using python" src="https://github.com/user-attachments/assets/ab1602d9-5b8f-449a-821f-9cdff5412b86" />
# Tabular Column

![1](https://github.com/user-attachments/assets/914bfb89-b804-41ac-901d-eafb7a6c1115)
# RESULT
The message signal, carrier signal, and amplitude modulated (AM) signal will be displayed in separate plots. The modulated signal will show amplitude variations corresponding to the amplitude of the message signal.
