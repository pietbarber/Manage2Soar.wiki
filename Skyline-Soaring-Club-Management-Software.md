# Skyline Soaring Club Management Software

## Background and History
We had several treasurers quit because the tracking tasks were too much work for a volunteer.  Tracking which pilot flew with whom, which glider they flew, when they took off, it was a mess. Back in those days, it involved paper.  The papers would get rained on, lost, smudged.  The people recording the logs had varying levels of penmanship, varying between "did you just have a stroke" to "I've seen finger paintings with better handwriting."  Any ambiguities were left for the treasurer to interpret.  

1999 We came up with an MS Excel spreadsheet for the duty officers to use.  The laptop technology wasn't that good back then, and the action of saving the excel spreadsheet to a 3.5 inch floppy drive was comical at best. The duty officer would mail a pile of checks to the treasurer, and email a copy of the excel spreadsheet directly to the treasurer.  We didn't keep a historical record of the spreadsheet or the paper duty logs. Once the flights were processed by the treasurer into QuickBooks, the logs were discarded. 

1999 The flight instructors would write an email about some of the flight instruction they gave.  They would privately share the email with all of the other flight instructors. These emails were kept for future reference. 

ca 2001. Skyline Soaring Club came up with a training syllabus.  It consisted of a table where each row was a training concept.  The instructor giving instruction to a student would write his initials and date if a student completed the task to a satisfactory level.  Unfortunately, the syllabus wasn't universally adopted among the instructors.  Since the syllabus tracking sheet was paper, it tended to get lost, rained on, taken home by the student. There were many shortcomings for maintaining the syllabus. 

2003. We had a professional C programmer who worked with the NIH who wrote UX and UI programs for medical researchers.  He had invented a series of C libraries to allow medical professionals to enter information about viruses or bacteriophages or whatever. He used that suite of C libraries to write a bespoke program that allows duty officers to have a consistent interface for entering user information.  A list of who was a member, what the rates were for the gliders, what the rates were for the tow planes were all kept in .txt files that were located on the club laptop.  Keeping those configuration files up to date was an administrative task, too! The logsheets were stored in ASN1 format.  The author of the ssclog program also wrote a program to convert the ssclog ASN1 logsheet programs into XML. 

2004. A freshly-minted flight instructor started writing a cgi-bin program to record all of the emails instructors had been sending since 1999.  There was a web interface created to allow a flight instructor to submit an essay about each flight instruction session, so long as they remembered to do it after they got home from the airport.  There was a way to restrict selected instruction reports from the student, in case the subject was coarsely-written or condescending. There was one event where an instructor failed proper OPSEC and the student (who was the subject of one of these coarsely-worded instruction reports) read his report.  He rage-quit the club on that day. 

2005. Skyline Soaring Club began recording the logsheets into a flight_info table in a PostgreSQL database. There was a cgi-bin perl program that accepted a file upload from the duty officer.  It processed the ASN1 file, converted it into an XML file, determined which people were listed on the logsheet, and wrote all the information to the flight_info table.  New members would have accounts created, the tow plane information would be logged separately into a towplane_data table. 

2009. 



