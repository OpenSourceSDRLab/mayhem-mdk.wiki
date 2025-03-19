# Download the flash tool
[Flash Download Tool](https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html)
![image](https://github.com/user-attachments/assets/6a4e2c7d-aca9-40e0-af6e-61fcd95bcffe)

# Download the release bin files
[bin files](https://github.com/OpenSourceSDRLab/mayhem-mdk/releases)
![image](https://github.com/user-attachments/assets/a16ea014-cedd-45ed-bb26-c09a588e80b6)

# Flash the firmware

Open the tool, and choose the correct chip. Choose Develop workmode and UART loadmode.  
![image](https://github.com/user-attachments/assets/94c8b0f2-edcf-4550-a920-52801b99edac)
![image](https://github.com/user-attachments/assets/84d3702e-3f0d-45a9-a430-8e4ea64934bf)


According the flashing readme.txt, set the parameters. 
![image](https://github.com/user-attachments/assets/be7ad087-de47-46a7-bea9-fd830c2bc67c)
bootloader.bin--->0x0     
portapack-external-module.bin--->0x10000    
partition-table.bin--->0x8000    

Note: You need to check the COM number after you plug the usb cable to the MDK (just plug the usb cable, do not need to click the DFU button of the MDK). For example, my COM is COM7, then I need to find this COM7 in the drop-down list and select it. Manual input is not allowed here, otherwise the software cannot execute. 

![image](https://github.com/user-attachments/assets/e5c5548b-dee8-4fcd-aa3d-bce12c3cb4ba)

