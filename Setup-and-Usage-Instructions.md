Instructions

### Setup steps:
- Download this file to your desktop: https://bootstrap.pypa.io/get-pip.py
- Open your Terminal app
- Type in "cd Desktop” and then hit Enter
- Type in “sudo python get-pip.py” and hit Enter
- Type “sudo pip install requests” and hit Enter
- Type “sudo pip install xmlutils” and hit Enter
- Download https://github.com/themarkjensen/python/blob/master/xml_to_csv_ignore.py
- Place the xml_to_csv_ignore.py file in its own directory (folder)

###Operating Instructions:
- Open the Terminal app
- Using the “cd” bash command, navigate to the directory containing the xml_to_csv_ignore.py file
- Run the python script:
  * Type “python xml_to_csv_ignore.py [path to XML file]"
  * You can also type “python xml_to_csv_ignore.py” and the script will prompt you to enter the path and file name of the XML file
  * After you’ve entered the XML file name, the system will download the XML file
  * Then the script will open the XML file and display a sample of the elements and structure of the XML file
  * The system will prompt you to enter the name of the element that should serve as the basis for rows (in most cases it will be “job” or something similar)
  * Enter the name of the element exactly (including case, etc) as it appears on the screen
  * The system will prompt you to enter the name of any elements that should be ignored in the processing. Those elements will not be included in the output CSV file (this is particularly useful if the XML file is large. You can ignore the element containing the description and so yield a smaller, digestible CSV file that can be opened in Excel)
  * Enter the name of the element or elements that should be excluded from the CSV output file. Enter the elements by name exactly as they appear on the screen. You can list multiple elements by separating them with a comma (,) (no spaces!)
 - The script will now complete the processing and put a CSV file in a new directory along with the XML file from which it was generated