Welcome to TriForce's Wiki Page
Members: Anh Pham, Brent Carey, Hieu Tran 
Mission: This page will be used to document our group's progress through the Robots course. It will follow the building and programming of our robot and give an overview of tasks we complete in class.

System Installation and Documentation (17/3/2015)

On the first day of this class, we set up our Raspberry Pi and then had our very first experience with Python programming language. After setting up all the connection by plugging in the monitor, mouse, keyboard, Ethernet and power cables, we installed a fresh Operating System, which called Raspbian, into the Raspberry Pi. By holding shift key while turning on the Pi, we entered the OS installation screen. We can install a new one from there by following the instruction.
![Installing OS](https://flic.kr/p/ASSPaG)
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/55828484@N08/22891869182/in/dateposted-public/" title="Screen Shot 2015-04-01 at 5.40.45 AM"><img src="https://farm1.staticflickr.com/737/22891869182_787c6a190c_b.jpg" width="950" height="794" alt="Screen Shot 2015-04-01 at 5.40.45 AM"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

The installation is pretty easy and straightforward but it will take a while.

When the installation was done we logged in the Raspberry Pi with username "pi" and password "raspberry". You can enter graphical GUI of your Pi like you are Windows by command "startx" but we prefered using command lines GUI. It is recommended to update and upgrade your Pi. With the internet cable already plugged in, we can do that by entering "sudo apt-get update" and "sudo apt-get upgrade" into the Terminal. This process also took a while.

Going to make a Python file, we simply used "nano hello.py" to create and edit a new Python file named "hello". In this session, we wrote " print("Hello World!") " into the file then saved. In order to compile and run the file, we entered "sudo python3 hello.py" into Terminal and then it shown the line "Hello World!" on the screen. That is how we made our very first Python program.

