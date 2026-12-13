Skyline Soaring Club is a glider club that operates out of Front Royal, Virginia.  It was founded in 1991, and currently has about 100 members. 

```mermaid
flowchart TD
    subgraph Era1["1991–2001: Paper & Floppy Disks"]
        A["1991: Paper Flight Sheets"] --> B["1999: Excel Logsheet on 3.5&quot; Floppies"]
        B --> C["2001: Private Instructor Emails &amp; Paper Syllabus"]
    end

    subgraph Era2["2003–2008: Custom C &amp; Early Databases"]
        C --> D["2003: ssclog.exe (C App + ASN.1/XML) → PostgreSQL"]
        C --> E["2004: cgi-bin Instructor Reports &amp; Student Syllabus"]
    end

    subgraph Era3["2009–2024: Unified Operations"]
        D --> F["2009: Automated Logsheet &amp; Instruction Portal"]
        E --> F
    end

    subgraph Era4["2025+: Modern Rewrite"]
        F --> G["2025: Manage2Soar (Ground-Up Rewrite)"]
    end
```

## 1991-2001: The Paper & Floppy Disk Era
Managing such a club has been a challenge since the beginning. In the early days, we had several treasurers quit because burden of tracking dues and hours flown was too much work for a volunteer.  Tracking which pilot flew with whom, which glider they flew, when they took off, it was a mess. Back in those days, it involved paper.  The papers would get rained on, lost, smudged.  The people recording the logs had varying levels of penmanship, varying between "did you just have a stroke" to "I've seen finger paintings with better handwriting."  Any ambiguities were left for the treasurer to interpret.  

### 1999 MS Excel 
We came up with an MS Excel spreadsheet for the duty officers to use.  The laptop technology wasn't that good back then, and the action of saving the excel spreadsheet to a 3.5 inch floppy drive was comical at best. The duty officer would mail a pile of checks to the treasurer, and email a copy of the excel spreadsheet directly to the treasurer.  We didn't keep a historical record of the spreadsheet or the paper duty logs. Once the flights were processed by the treasurer into QuickBooks, the logs were discarded. 

### 1999 Flight Instruction records via email 
The flight instructors would write an email about some of the flight instruction they gave.  They would privately share the email with all of the other flight instructors. These emails were kept for future reference. 

### 2001 Club Training Syllabus started
Skyline Soaring Club came up with a training syllabus.  It consisted of a table where each row was a training concept.  The instructor giving instruction to a student would write his initials and date if a student completed the task to a satisfactory level.  Unfortunately, the syllabus wasn't universally adopted among the instructors.  Since the syllabus tracking sheet was paper, it tended to get lost, rained on, taken home by the student. There were many shortcomings for maintaining the syllabus. 

## 2003-2005: Custom C Tools & Early Databases
2003 We had a professional C programmer who worked with the NIH who wrote UX and UI programs for medical researchers.  He had invented a series of C libraries to allow medical professionals to enter information about viruses or bacteriophages or whatever. He used that suite of C libraries to write a bespoke program that allows duty officers to have a consistent interface for entering user information.  A list of who was a member, what the rates were for the gliders, what the rates were for the tow planes were all kept in .txt files that were located on the club laptop.  Keeping those configuration files up to date was an administrative task, too! The logsheets were stored in ASN1 format.  The author of the ssclog program also wrote a program to convert the ssclog ASN1 logsheet programs into XML. 

### 2004 New LAMP system to record flight instruction 
A freshly-minted flight instructor started writing a cgi-bin program to record all of the emails instructors had been sending since 1999.  There was a web interface created to allow a flight instructor to submit an essay about each flight instruction session, so long as they remembered to do it after they got home from the airport.  There was a way to restrict selected instruction reports from the student, in case the subject was coarsely-written or condescending. There was one event where an instructor failed proper OPSEC and the student (who was the subject of one of these coarsely-worded instruction reports) read his report.  He rage-quit the club on that day. All of the emails that were retained since 1999 were back-filled into this instructor_reports table. In addition, the first attempt to have the syllabus proficiency items got recorded into a separate table, student_syllabus. 

### 2005 Import Flight Information to a database
Skyline Soaring Club began recording the logsheets into a flight_info table in a PostgreSQL database. There was a cgi-bin perl program that accepted a file upload from the duty officer.  It processed the ASN1 file, converted it into an XML file, determined which people were listed on the logsheet, and wrote all the information to the flight_info table.  New members would have accounts created, the tow plane information would be logged separately into a towplane_data table. 

## 2009: Unifying Flight Logs & Instruction
2009 A major effort was started to combine the instructor reports and the flight information.  The design required the system detect when an instructor flew with a student.  The instructor would receive an email asking him to fill in a flight instruction report. The new system combined the two separate programs from before. The instructor would score each item in the syllabus relevant to the student's instructional activity. Any instructor who hadn't completed an instructors report would get naggy emails for 30 days after the flight instruction. After the instruction report was written and syllabus items were scored, the whole report was sent to all of the instructors and to the student.  The concept of instructor-only reports was retired. A web form on the members-only section of the website allowed students and instructors to review the collection of instruction records at any time. 

## 2023 - Present: The Manage2Soar Rewrite
### 2023 Rewrite inevitable 
It became apparent that the aging cgi-bin programs were no longer maintainable.  The old ssclog.exe program was increasingly difficult to maintain, too.  New features were very difficult to add.  It was decided that the whole thing had to be rewritten from scratch. 

### April 2025 Began Serious Effort for rewrite
After two years of procrastinating (or...uh... requirements-gathering!  That's it!) this rewrite project started with serious effort. 

## 2026 - Going Live with Manage2Soar
March 2026: Skyline Soaring Club transitions "all-in" to the Manage2Soar platform, including management for duty roster, email lists, instruction management, equipment and maintenance logs, source-of-truth membership management and much more! 

### July 2026 First Customers
Manage2Soar is mature enough to start having other clubs use it as its management platform. North Florida Soaring Society and Harris Hill offer to be beta-testers for the software, and to help find ways to make the platform better



