This script scans a list of hosts for subdomains and gathers information about them, including:

Source (Web or DNS)
IP Address
Location (Country, Region, City)
ISP (Internet Service Provider)
Cloud Service (if applicable)
Errors encountered during the process
Requirements:

Python 3
Libraries: requests, dnspython, socket, csv, alive_progress (can be installed using pip install requests dnspython socket csv alive-progress)
Installation Instructions:

Linux (Ubuntu/Debian):

Install the required libraries:
Bash
sudo apt update
sudo apt install python3 python3-pip
pip3 install requests dnspython socket csv alive-progress
Use code [with caution.](https://github.com/faq#coding)

Clone the repository containing the script (assuming it's on Github):
Bash
git clone https://github.com/<your-username>/<your-repository>.git
Use code [with caution.](https://github.com/faq#coding)

Navigate to the directory containing the script:
Bash
cd <your-repository>
Use code [with caution.](https://github.com/faq#coding)

Run the script:
Bash
python3 subdomain_scanner.py -f <path/to/file.txt> -o <output_filename.csv>
Use code [with caution.](https://github.com/faq#coding)

Windows:

Install Python 3 from the official website (https://www.python.org/downloads/windows/) and ensure you check the "Add Python 3.x to PATH" option during installation.

Install the required libraries using pip:

pip install requests dnspython socket csv alive-progress
Clone the repository containing the script (assuming it's on Github):
git clone https://github.com/<your-username>/<your-repository>.git
Navigate to the directory containing the script using the command prompt:
cd <your-repository>
Run the script:
python subdomain_scanner.py -f "<path\to\file.txt>" -o "<output_filename.csv>" (**Note the backslashes in the file path**)
MacOS:

Install Python 3 using Homebrew (https://brew.sh/) or the official website (https://www.python.org/downloads/macos/).

Install the required libraries using pip:

pip install requests dnspython socket csv alive-progress
Clone the repository containing the script (assuming it's on Github):
Bash
git clone https://github.com/<your-username>/<your-repository>.git
Use code [with caution.](https://github.com/faq#coding)

Navigate to the directory containing the script using the terminal:
Bash
cd <your-repository>
Use code [with caution.](https://github.com/faq#coding)

Run the script:
Bash
python3 subdomain_scanner.py -f <path/to/file.txt> -o <output_filename.csv>
Use code [with caution.](https://github.com/faq#coding)

Explanation of Arguments:

-f: Path to the file containing the list of hosts to scan (required).
-o: Output filename for the CSV report (optional, defaults to "Foundsubs.csv").
