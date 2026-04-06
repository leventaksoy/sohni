***** AIM *****
This Perl code implements a previously proposed technique using AES and the logic locking technique using XNOR/XNOR gates and 
an IC protection strategy using a lightweight cryptography algorithm and an SFLT/DFLT logic locking and LUT-based obfuscation techniques

***** USAGE *****
The usage of the Perl code can be given as follows which can be obtained after running the "perl sohni.pl -h" command:

Usage:       perl sohni.pl -b=<FileName> -v=<FileName> -t=0-1 -a=0-12 -s=0/1 -o=<str> -lutobf -mls=2-6 -og=0/1 -llt=0-3 -dc=<int> -lib=tsmc65/nangate45 -ge=low/medium/high -lec -gv=19-23 -rtl -seed=<int> -p=<FileName> -rm -verb -h 
b:           Original circuit in bench                                                                                                                                                                                                 
v:           Original circuit in Verilog                                                                                                                                                                                               
t:           Threat to be mitigated by default it is overproduction                                                                                                                                                                    
               0: Overproduction using XOR/XNOR logic locking                                                                                                                                                                          
               1: Piracy and overproduction using SFLT/DFLT (+ LUT-based obfuscation)                                                                                                                                                  
a:           Cipher to lock the original circuit by default it is SIMON 32/64                                                                                                                                                          
               0:  AES 128                                                                                                                                                                                                             
               1:  AES 192                                                                                                                                                                                                             
               2:  AES 256                                                                                                                                                                                                             
               3:  PRESENT 80                                                                                                                                                                                                          
               4:  PRESENT 128                                                                                                                                                                                                         
               5:  SIMON 16/32                                                                                                                                                                                                         
               6:  SIMON 24/48                                                                                                                                                                                                         
               7:  SIMON 32/64 till Round 12                                                                                                                                                                                           
               8:  SIMON 32/64 till Round 16                                                                                                                                                                                           
               9:  SIMON 32/64                                                                                                                                                                                                         
               10: SIMON 64/96                                                                                                                                                                                                         
               11: SIMON 128/128                                                                                                                                                                                                       
               12: ASCON 128/128                                                                                                                                                                                                       
s:           Locking strategy when t is 0 by default it is 0                                                                                                                                                                           
               0: single output - locking the designated logic cone                                                                                                                                                                    
               1: whole circuit - locking the gates randomly                                                                                                                                                                           
o:           Output to be locked when t is 1 and t and s are 0 by default it is automatically generated                                                                                                                                
lutobf:      Apply LUT-based obfuscation on the LWC circuit when t is 1 by default is does not                                                                                                                                         
mls:         Maximum LUT size when t is 1 by default it is 4                                                                                                                                                                           
og:          Technique for the LUT-based obfuscation when t is 1 by default it is 1                                                                                                                                                    
               0:  Obfuscate all the gates connected in the original design through the cipher                                                                                                                                         
               1:  Obfuscate only the gates connected in the original design through the cipher which includes gates in the cipher                                                                                                     
llt:         Logic locking technique when t is 1 by default it is 2                                                                                                                                                                    
               0: ANTISAT                                                                                                                                                                                                              
               1: SARLock                                                                                                                                                                                                              
               2: TTLock                                                                                                                                                                                                               
               3: CAC                                                                                                                                                                                                                  
dc:          Delay constraint during the synthesis in ps by default it is 80000                                                                                                                                                        
lib:         Design library by default it is nangate45                                                                                                                                                                                 
ge:          Effort during the generic synthesis while synthesizing the LWC circuit by default it is high                                                                                                                              
lec:         Runs the LEC to check if the original design is equivalent to the locked one under the secret key by default it does not                                                                                                  
gv:          Genus version in year by default it is 19                                                                                                                                                                                 
rtl:         Assumes that the original circuit in Verilog includes array type of input/output descriptions by default it does not                                                                                                      
seed:        Seed for the random number generator used to determine the secret key by default it is 1                                                                                                                                  
p:           File including paths to the solvers and tools by default it is paths.pl                                                                                                                                                   
rm:          Removes the unnecessary files by default it does not                                                                                                                                                                      
verb:        Prints comments during execution by default it does not                                                                                                                                                                   
h:           Prints this screen                                                                                                                                                                                                        
Description: This code implements the previously proposed technique against overproduction and another IC protection strategy using a cipher, and hardware obfuscation and logic locking techniques against overproduction and piracy                 
Examples:    perl sohni.pl -b=../examples/b17_C.bench -t=0 -a=0 -lec -rm -verb            *Mitigation using AES and XOR/XNOR logic locking technique against overproduction                                                            
             perl sohni.pl -v=../examples/adder.v -t=0 -a=0 -lec -rm -verb                *Mitigation using AES and XOR/XNOR logic locking technique against overproduction                                                            
             perl sohni.pl -b=../examples/b17_C.bench -t=1 -a=9 -lutobf -lec -rm -verb    *Mitigation using SIMON 32/64 and TTLOCK logic locking and LUT-based obfuscation techniques against overproduction and piracy  
             perl sohni.pl -v=../examples/adder.v -t=1 -a=9 -lutobf -lec -rm -verb        *Mitigation using SIMON 32/64 and TTLOCK logic locking and LUT-based obfuscation techniques against overproduction and piracy                

***** IO FILES *****
SOHNI takes the original circuit in bench or Verilog as an input and returns the locked circuit in bench and Verilog.

***** DEPENDENCIES *****
SOHNI requires Cadence Genus for logic synthesis, Cadence Conformal for formal verification, ABC for file conversion, a QBF solver for LUT-based obfuscation, and a SAT algorithm for finding the encrypted data.
The open-source tools can be obtained from the following sites:
ABC - https://github.com/berkeley-abc/abc; 
QBF solver depQBF - https://github.com/lonsing/depqbf;
SAT solver cryptominisat - https://www.msoos.org/cryptominisat5/.
Since a design library is required for logic synthesis, the open source Nangate 45 nm design library is also provided.
The locations of tools, solvers, and design libraries should be given in a file. Please check the "paths.pl" file as an example.
SOHNI was tested under Linux running Perl v5.26.1 and Cadence 2019 and 2023 EDA versions with TSMC 65 nm and Nangate 45 nm design libraries.

***** CONTACT *****
Please contact Levent Aksoy (leventaksoy@taltech.ee) if you have any trouble running the code and suggestions and/or comments.
