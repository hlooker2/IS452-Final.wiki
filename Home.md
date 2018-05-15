Welcome to the IS452-Final wiki!

The initial proposal for my final project in 452 was to work with the IPM data and be able to
come to reasonable conclusions about that data. I quickly came to realize that it wasn’t going to
be as simple as it sounded. There is a large backlog of data that has been uncleaned and
untouched. Other questions I had were when was the last data collected, cleaned, and organized?
I started dissecting the data provided to me through box to understand how what I can do in my
role to streamline the process for future employees and faculty. I realized I needed to make a
game plan before I could move forward and make sense of what is happening with the data or
even begin to start planning to clean up the data and create valid deductions. I also believe it may
be best to work with earlier data to make sure all data is easily accessible and the same across the
board.
Collect all data in the same place. Most recent data to furthest back data.
Clean the data
Create an excel template or alter the current one so that all the data collected by multiple
employees are collected in the same way and are consistent.
Create a python script that will transform the excel template to data that will successfully be read
by software such as Open Refine.
I was able to work with our current data within data refine. I forgot how powerful of a tool
open refine is and I think it would be a critical tool for processing the data. I may even be able to
use this tool for cleaning up the previous data. What I find the most useful about open refine is
the ability to use text facets. I was able to sort the data by location and year with multiple text
facets. Once the data is sorted to that level, I was able to start making reasonable deductions
about the data. For example, it is very easy to see how many pests were reported in a location per
month per year. I have some further ideas about how to use Open Refine. What I find even more
helpful is to track pests based on their threat level. We are collecting data on pests that can be
harmful to people, collections, or both people and collections. I like the flexibility to see how
many book lice was found in each collection during a specified year.
Conduct research to determine how open refine will output data.
Determine if open refine will create tables of data and if not what will be the best way to create
tables.
Work with other staff members with using open refine to determine if this software will be
realistic.
After further experimentation, I was able to quickly select the data I was looking for and
export that data. From there I opened the document and created a graph that was easily
understandable.
I would now like to outline future goals based on some issues I came across during this
learning process. I was able to learn how to execute python code from excel which is a very
Heidi Looker
Python Final Project
beneficial skill to have. I conducted research and determined xlwings was the most
straightforward add-on to excel to download and work with. Xlwings is a python interpreter. I
was able to use this within the developer tool to call the python program that Elizabeth provided
and that I made minor alterations to. It worked! The program read in the sheet and outputted a
document. The document did come out blank, but it was exciting to see this tool work. While the
template and the program will need some work, I think I have made great strides to get this
project on track.
I have also worked with the excel template that the unit has been using this year. I played
around with the python file that was provided, and I determined that it is a great starting point,
but I believe the excel template needs to be more bare-boned to use the program to it’s fullest. I
am trying to think of a solution that would not require the spreadsheet to be copied and pasted
from the more detailed sheet to a more basic sheet. I also decided to give the program a go with a
basic format of the template, and it read the data and exported what I wanted it to. I was then
able to open the csv with open refine. So at this point, I had all the data collected from one unit
for the entire year. I exported the data and realized there wasn’t a good way for me to make a
graph with all that data. My goal was to track each bug type for the whole year. The only solution
I could think of is to use open refine and export each group by bug type. That would equal
roughly 42 different graphs per location per year which seems very excessive.
I also discussed the template with Miriam to see what sort of goals she would like to see
implemented in the future. We both agreed that adding the past month and past year rows would
be great references to have at a glance. I am not sure how to do this without manually changing
all of the templates or calculating it by hand. I think I need to think about that a little bit further.
Attached to my documents you will find a sample template, python file, pdf with cells and
graph.