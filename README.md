# FIR-FILTER-DESIGN
# EXP 4 c: Design-of-FIR-Digital-Filter-using-Hanning-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Hanning-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc ; 
        close ; 
        M=input('Enter the Odd Filter Length ='); 
        Wc=input('Enter the Digital Cut off frequency ='); 
        alpha= (M -1)/2 // Center Value 
        for n = 1:M 
        if (n ==alpha+1) 
        hd(n) = Wc/ %pi ; 
        else 
        hd(n) = sin(Wc *((n -1)-alpha)) /(((n -1)-alpha)*%pi); 
        end 
        end 
        // hanning Window 
        for n = 1:M 
        W(n) = 0.5-(0.5*cos((2*%pi*(n-1))/(M-1))); 
        end 
        //Windowing filter coefficients 
        h = hd.*W; 
        disp(h,'Filter Coefficients are') 
        [hzm,fr]= frmag (h,256) ; 
        subplot(2 ,1 ,1) 
        plot(2*fr, hzm) 
        xlabel( ' Normalized Digital Frequency w'); 
        ylabel( 'Magnitude '); 
        title( ' Frequency Response of  FIR LPF using Hanning Window ') 
        hzm_dB = 20* log10 (hzm); 
        subplot (2 ,1 ,2); 
        plot(2*fr , hzm_dB); 
        xlabel( ' Normalized Digital Frequency W' ); 
        ylabel( 'Magnitude in dB'); 
        title('Frequency Response of FIR LPF using Hanning Window'); 

# CALCULATION:

<img width="864" height="1424" alt="WhatsApp Image 2026-12-08 at 9 56 07 PM (1)" src="https://github.com/user-attachments/assets/6d761596-772e-4648-956c-a074e76dc48b" />

<img width="864" height="1363" alt="WhatsApp Image 2026-12-08 at 9 56 08 PM" src="https://github.com/user-attachments/assets/2a450910-bad9-4b55-b148-ad80d26f346f" />

<img width="802" height="1550" alt="WhatsApp Image 2026-12-08 at 9 56 09 PM" src="https://github.com/user-attachments/assets/bc7db1e5-6b5c-404f-9803-cec694cc72a4" />




# OUTPUT: 
<img width="1600" height="763" alt="86f6338f-cbc4-415e-a77e-eb383dc72fe0" src="https://github.com/user-attachments/assets/39955101-be55-4716-b37b-c45316bc5244" />

# RESULT: 

Thus design of low pass FIR digital filter using-Hanning-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc;
        clear;
        close;
        
        N = 21;               
        wc = %pi / 2;         
        alpha = (N - 1) / 2;  
        
        hd = zeros(1, N);
        for n = 0 : N-1
            if n == alpha then
                hd(n+1) = 1 - (wc / %pi);
            else
                hd(n+1) = -sin(wc * (n - alpha)) / (%pi * (n - alpha));
            end
        end
        
        w = zeros(1, N);
        for n = 0 : N-1
            w(n+1) = 0.5 - 0.5 * cos((2 * %pi * n) / (N - 1));
        end
        
        h = hd .* w;         
        
        [H, w_freq] = frmag(h, 256); 
        
        figure;
        subplot(2, 1, 1);
        plot2d3(0:N-1, h);          
        plot(0:N-1, h, 'ro');       
        xtitle('Impulse Response', 'n', 'h(n)');
        xgrid(1);
        
        subplot(2, 1, 2);
        H_dB = 20 * log10(H);       
        plot(w_freq, H_dB);
        xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
        xgrid(1);

# OUTPUT: 
<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/adf64d67-0cbd-4cc4-a75e-9b1ed9bd855e" />


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Hanning-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc;
        clear;
        close;
        
        N = 21;               
        wc1 = %pi / 4;        
        wc2 = 3 * %pi / 4;    
        alpha = (N - 1) / 2;  
        
        hd = zeros(1, N);
        for n = 0 : N-1
            if n == alpha then
                hd(n+1) = (wc2 - wc1) / %pi;
            else
                hd(n+1) = (sin(wc2 * (n - alpha)) - sin(wc1 * (n - alpha))) / (%pi * (n - alpha));
            end
        end
        
        w = zeros(1, N);
        for n = 0 : N-1
            w(n+1) = 0.5 - 0.5 * cos((2 * %pi * n) / (N - 1));
        end
        
        h = hd .* w;         
        
        [H, w_freq] = frmag(h, 256); 
        
        figure;
        subplot(2, 1, 1);
        plot2d3(0:N-1, h);          
        plot(0:N-1, h, 'ro');       
        xtitle('Impulse Response', 'n', 'h(n)');
        xgrid(1);
        
        subplot(2, 1, 2);
        H_dB = 20 * log10(H);       
        plot(w_freq, H_dB);
        xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
        xgrid(1);

# OUTPUT: 

<img width="1917" height="876" alt="image" src="https://github.com/user-attachments/assets/0d24d6d8-834d-4cc5-bc8c-db1b8105ca33" />

# RESULT: 
Thus design of BAND pass FIR digital filter using-Hanning-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

        clc;
        clear;
        close;
        
        N = 21;               
        wc1 = %pi / 4;        
        wc2 = 3 * %pi / 4;    
        alpha = (N - 1) / 2;  
        
        hd = zeros(1, N);
        for n = 0 : N-1
            if n == alpha then
                hd(n+1) = 1 - ((wc2 - wc1) / %pi);
            else
                hd(n+1) = (sin(wc1 * (n - alpha)) - sin(wc2 * (n - alpha))) / (%pi * (n - alpha));
            end
        end
        
        w = zeros(1, N);
        for n = 0 : N-1
            w(n+1) = 0.5 - 0.5 * cos((2 * %pi * n) / (N - 1));
        end
        
        h = hd .* w;         
        
        [H, w_freq] = frmag(h, 256); 
        
        figure;
        subplot(2, 1, 1);
        plot2d3(0:N-1, h);          
        plot(0:N-1, h, 'ro');       
        xtitle('Impulse Response', 'n', 'h(n)');
        xgrid(1);
        
        subplot(2, 1, 2);
        H_dB = 20 * log10(H);       
        plot(w_freq, H_dB);
        xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
        xgrid(1);

# OUTPUT: 
<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/62258a4c-db71-493e-a26f-f4ac04c2b61e" />


# RESULT: 
Thus design of BAND STOP FIR digital filter using-Hanning-Window waveforms were plotted and output was verified.
