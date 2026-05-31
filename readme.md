install sqlmap on termux/linux
.
pkg update
pkg install python git
git clone https://github.com/sqlmapproject/sqlmap.
cd sqlmap
python sqlmap.py -h "your website"
