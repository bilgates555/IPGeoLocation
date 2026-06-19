Step 1: Open your Kali Linux operating system. Use the following command to install the tool.
git clone https://github.com/maldevel/IPGeoLocation
Step 2: Use the following command to move in the directory of the tool.
cd IPGeoLocation
ls
Step 3: Now the tool has been downloaded. Now you have to install the requirements using the following commands.
pip3 install -r requirements.txt --user
Step 4: Now you have to give permission to the tool using the following command.
chmod +x ipgeolocation.py
Step 3: All the requirements have been installed. To run the tool use the following commands.
./ipgeolocation.py
Usage
Example 1: Use the IPGeoLocation tool to know your own IP information.
./ipgeolocation.py -m 
