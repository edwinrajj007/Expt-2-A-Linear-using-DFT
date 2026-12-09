### EXPT 2a: LINEAR CONVOLUTION-USING-DFT


### AIM

To perform and verify linear convolution operation of two given sequences using SCILAB.

### APPARATUS REQUIRED

PC installed with SCILAB

### PROGRAM:

LINEAR CONVOLUTION
clc;
clear;
x = [1 1 1 1];
h = [1 2 3 4];
m = length(x);
n = length(h);
a=0:1:m-1;
b=0:1:n-1;
subplot(3,1,1);
plot2d3(a,x);
xlabel('Time');
ylabel('Amplitude');
title('Graphical Representation of Input Signal X');
subplot(3,1,2);
plot2d3(b,h);
xlabel('Time');
ylabel('Amplitude');
title('Graphical Representation of Impulse Signal h');
for i = 1: n+m-1
conv_sum = 0;
for j = 1:i
if (((i-j+1) <= n)&(j <=m))
conv_sum = conv_sum + x(j)*h(i-j+1);
end;
y(i) = conv_sum;
end;
end;
disp(y,'Convolution Sum using Direct Formula Method = ')
subplot(3,1,3);
plot2d3(y)
title('Graphical Representation of output Signal y');





### CALCULATIONS:

<img width="986" height="1600" alt="WhatsApp Image 2026-12-09 at 10 40 56 PM" src="https://github.com/user-attachments/assets/ae6be8cb-7462-44cd-bd8d-7f2b21ca8bc6" />

<img width="913" height="1508" alt="WhatsApp Image 2026-12-09 at 10 41 14 PM" src="https://github.com/user-attachments/assets/7444920a-c1e9-4f4f-8b5d-4ff24c75570a" />

<img width="897" height="1484" alt="WhatsApp Image 2026-12-09 at 10 41 33 PM" src="https://github.com/user-attachments/assets/4254d31c-368b-4000-9111-9f59a68035ad" />

### SAMPLE OUTPUT:

<img width="676" height="452" alt="image" src="https://github.com/user-attachments/assets/e581fbfc-436b-49fe-8b8d-c30c13b7ec01" />




### RESULT:
Thus, the linear convolution of the two given sequences were performed and its result was verified.
