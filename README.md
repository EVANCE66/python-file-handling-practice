# Python file handling: practice exercises

Practice notebook from Virel Data Lab. Creating, writing and reading text files with Python.

## Writing and reading sales.txt

1. Create a file and write to it

~~~python
with open("sales.txt","w") as file:
  file.write("Monday:4500\n")
  file.write("Tuesday:6000\n")
  file.write("Wednesday:3500\n")
~~~

2. Read the whole file

~~~python
with open("sales.txt","r") as file:
  content=file.read()
print(content)
~~~

Output:

~~~
Monday:4500
Tuesday:6000
Wednesday:3500

~~~

The blank line at the end is there because the last line already ends with `\n` and `print()` adds another one.

3. Read the file as a list of lines

~~~python
with open("sales.txt", "r") as file:
    lines = file.readlines()

print(lines)
# ['Monday:4500\n', 'Tuesday:6000\n', 'Wednesday:3500\n']
~~~

## Exercises with student.txt

1. Create a file called student.txt and write the information into it

~~~python
with open("student.txt", "w") as file:
  file.write("Name: Evance\n")
  file.write("Course: Data Science\n")
  file.write("Country: Kenya\n")
~~~

2. Open student.txt in reading mode and display its entire contents

~~~python
with open("student.txt", "r") as file:
 details=file.read()
 print(details)
# Name: Evance
# Course: Data Science
# Country: Kenya
~~~

3. Use readlines() to retrieve the information and display it

~~~python
with open("student.txt", "r") as file:
  details=file.readlines()
  print(details)
# ['Name: Evance\n', 'Course: Data Science\n', 'Country: Kenya\n']
~~~

4. The difference between "w" and "a"

"w" writes to a file and may overwrite the text that is already in it. "a" adds new text at the end of the existing text and does not overwrite what is already there.

## Notes

- `open()` takes a filename and a mode. The mode decides what happens: `"r"` reads an existing file, `"w"` writes (and creates the file if it is missing), `"a"` appends (and also creates the file if it is missing).
- Opening a file that does not exist in `"r"` mode raises a FileNotFoundError.
- `read()` returns one string, `readline()` returns one line, and `readlines()` returns a list with one string per line.
- `with open()` closes the file automatically when the block ends.
- Opening an existing file in `"w"` mode erases its content first, so use `"a"` to keep it.
- Each line from `readlines()` still ends with `\n`. `strip()` removes it.

## Running it

Open `python_file_handling.ipynb` in Google Colab or Jupyter and run the cells in order. Running it creates sales.txt and student.txt in the notebook's working folder. In Colab these files are temporary and disappear when the session ends.

Instagram: @virel_digital
