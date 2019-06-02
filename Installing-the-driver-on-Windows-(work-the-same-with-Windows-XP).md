The following is shown using a 6321 cli reader, but the process is the same across the board.
> First, you must install the driver provided in the repo.
> 
> In device manager, you should see your Omnikey listed under "Smart card readers"
> Right click on the Omnikey, then select "Properties"
> ![1](https://user-images.githubusercontent.com/13852784/37375974-513af2c8-26df-11e8-8f2a-9351d7c54c15.png)
> 
> In the properties for the Omnikey, click the "Drivers" tab
> ![2](https://user-images.githubusercontent.com/13852784/37375975-516c3086-26df-11e8-9e6f-39fccf5704c0.png)
> 
> In the drivers page, click "Update Driver"
> ![3](https://user-images.githubusercontent.com/13852784/37375977-5185e738-26df-11e8-97d8-5020b9ac16e6.png)
> 
> Click on "Browse my computer for driver software"
> ![4](https://user-images.githubusercontent.com/13852784/37375979-51c4cf70-26df-11e8-9450-fb34072a761f.png)
> 
> Click on "Let me pick from a list of available drivers on my computer"
> ![5](https://user-images.githubusercontent.com/13852784/37375980-522f508e-26df-11e8-998a-d847b4ed267c.png)
> 
> Click on "Have Disk..."
> ![6 5](https://user-images.githubusercontent.com/13852784/37375981-527ebba6-26df-11e8-9541-cef789872eb0.png)
> 
> Click on "Browse"
> ![6](https://user-images.githubusercontent.com/13852784/37375982-52da6abe-26df-11e8-9f06-18cbb418fd60.png)
> 
> Click on "This PC"
> Then select you C:\ drive
> ![7](https://user-images.githubusercontent.com/13852784/37375983-537426a4-26df-11e8-9616-5ff6435c920c.png)
> 
> Click on the folder entitled "OMNIKEY" (or where ever you installed the Omnikey driver)
> ![8](https://user-images.githubusercontent.com/13852784/37375984-53d7b7fa-26df-11e8-88ec-0c128d1ad05d.png)
> 
> Click on the folder entitled "5x21_V1_2_0_14"
> ![9](https://user-images.githubusercontent.com/13852784/37375985-53fdaeec-26df-11e8-97ef-96e8b88c8ecd.png)
> 
> Click on the folder entitled "W32"
> ![10](https://user-images.githubusercontent.com/13852784/37375986-5481a8c8-26df-11e8-80f9-7f96e4369ad2.png)
> 
> Click on the file called "cxru0wdm"
> Click "Open"
> ![11](https://user-images.githubusercontent.com/13852784/37375987-560ef8f8-26df-11e8-9d14-630defc65cb3.png)
> 
> Click "OK" in the "Install From Disk" window
> ![12](https://user-images.githubusercontent.com/13852784/37375988-565e66fe-26df-11e8-8ad2-6245fe7752a6.png)
> 
> Click "Next" in the update drivers window
> ![13](https://user-images.githubusercontent.com/13852784/37375989-56cf66ce-26df-11e8-834a-3b4d2e232ca1.png)
> 
> Now if you go back into the properties of your Omnikey, you should see that the driver has been downgraded, so it should now work with the software provided in this repo!
> ![14](https://user-images.githubusercontent.com/13852784/37375991-575f9a96-26df-11e8-9cf9-62015e51eec2.png)



If all goes well you should be able to execute `iclass.exe read` to read a card and `iclass.exe write` to write to a card.

![writing](https://cloud.githubusercontent.com/assets/166333/15988852/a08fa5d0-302d-11e6-99c5-3b80d4a7d195.png)