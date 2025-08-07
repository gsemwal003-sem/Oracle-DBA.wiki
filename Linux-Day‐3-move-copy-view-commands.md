📖 1. View File Content

✅ First 10 lines:

head -10 f1002

🔹 Shows the first 10 lines of file f1002.

✅ Last 10 lines:

tail -10 f1002

🔹 Shows the last 10 lines of file f1002.


---

📝 2. Write & Read Files

✅ Write into file:

cat > f1002

🔹 Writes content to f1002. Ends with Ctrl + D.

✅ Append to file:

cat >> f1002

🔹 Appends new content at the end of f1002.

✅ Redirect content from one file to another:

cat f1002 > f2002

🔹 Copies contents of f1002 to f2002.

✅ Read a file:

cat f1002

🔹 Displays the content of file f1002.


---

🔢 3. Count Content

✅ Count lines:

wc -l f1002

✅ Count words:

wc -w f1002

✅ Count characters:

wc -c f1002


---

🔍 4. Search Inside File

✅ Basic search:

grep linux f1002

🔹 Finds all lines containing the word linux.

✅ Search ignoring case:

grep -i linux f1002

✅ Exclude lines with a word:

grep -v linux f1002

✅ Ignore case while excluding:

grep -iv linux f1002

✅ Page-wise viewing with search:

grep linux f1002 | more

🔹 Useful when output is long.


---

📂 5. Copy/Paste Files

✅ Copy file to directory:

cp f1002 u001/

✅ Copy file and rename:

cp f1002 u001/f01

✅ Create a directory:

mkdir u001/f01


---

🔄 6. Move or Rename Files

✅ Move file:

mv f1002 u002/

✅ Move file to absolute path:

mv f1002 /home/ec2-user/f1002

✅ Rename file:

mv f1002 f1002.new


---

🗑️ 7. Remove Files/Directories

✅ Remove a file:

rm f001


---

📁 8. Directory Management

✅ Copy directory recursively:

cp -r u001/ u004/

✅ List directory contents:

ls -l u001

✅ Move directory:

mv u001/ u004/

✅ List with details and hidden files:

ls -rtl


---

📘 Summary Table

Task	Command	Example

Show top lines	head -10 file	head -10 f1002
Show bottom lines	tail -10 file	tail -10 f1002
Create/overwrite	cat > file	cat > f1002
Append to file	cat >> file	cat >> f1002
Line count	wc -l file	wc -l f1002
Search word	grep word file	grep linux f1002
Copy file	cp file dir/	cp f1002 u001/
Rename file	mv old new	mv f1002 f1002.new
Remove file	rm file	rm f001