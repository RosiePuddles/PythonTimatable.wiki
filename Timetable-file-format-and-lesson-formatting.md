# Timetable File (<code>timetable.txt</code>)
This is a normal text file, but the lines all have different meanings and need to formatted appropriately. The timetable is assumed to start on a Monday and is over 5 days in a week. If more than 5 days are given in the file, the timetable will be split into 5 day weeks and circulated in the order given.
```|``` are used as item separators, and ```;``` are used as separators within items. This is only used in reference to times and teachers.
An example file can be seen below.
```
Maths|Computer Science|Chemistry
Mr Smith;Dr Cole|Mrs Drulia;Miss Jones|Mr Owens
9:00;10:00|10:00;11:00|11:20;12:20|12:20;13:20|14:20;15:20|15:20;16:20
2021/1/11
01M2|01||20C2|10CS1t=14:00;15:10|11P3
```
|Line number|Line name|Explanation|
|---|---|---|
|1|Subjects|List of all subjects separated by a \||
|2|Teachers|List of all teachers, in the same order as subjects. All the teachers for the subject should be separated by ;, and the set of teachers by subject should be separated by a \|. In the example above, Mr Smith and Dr Cole are the teachers for Maths|
|3|Lesson times|List of the usual lesson times for each day in the format ```start_time;end_time```, separated by a \||
|4|Timetable start date|The date of the first day of the timetable. In the example the timetable starts on the 11th of January 2021, and this is when the first line of the timetable will be on. This day is assume to be a Monday.|
|5+|Timetable|All lines after are read as timetable entries. Each line is one day, and is separated by lesson. Lesson formatting can be seen below|

## Lesson Formatting
Each lesson has an associated lesson code, which contains all the information about a lesson
### Normal Lesson
A normal lesson will have a fairly simple lesson code. In the example, the first lesson is a normal lesson and has the lesson code ```01M2```. We can be read this in 3 parts:
1. The first value, ```0```, is the subject and is the index of the subject in the subject list, with the first item being index 0. So in the example, ```0``` refers to maths
2. The second value, ```1```, refers to the teacher and is the index of the teacher in the list of teachers for the previously specified subject, with the first teacher being index 0. In the example, ```1``` is given for maths, meaning the teacher is Dr Cole
3. The rest of the code, ```M2```, is read as the room in which the lesson is taking place, in this example M2. This can include spaces and any character except a |. This value is not required and can be omitted.

### Free Periods
In the example timetable file, there is a lesson with no associated code. This is designated as a 'free' lesson and is timetabled as such. No code is required for a 'free' lesson. A room can be specified though.

### Custom Time Slots
If a lesson falls outside of the stated schedule, a custom time can be given to it. In the example timetable file, a lesson code of ```10CS1t=14:00;15:10``` is given. The first part of this, before the ```t=``` can be read as normal as described in the [normal lesson](#normal-lesson) section. The ```t=14:00;15:10``` refers to the time this lesson is scheduled. This is formatted as ```start_time;end_time```. This should be the last part of the lesson code as anything after the ; will be read as a time, and if additional information is given after this, the code will return an error.