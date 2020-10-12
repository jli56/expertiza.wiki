# OSS Projects on Expertiza for Fall 2020： E2065. Fix view in student_task/list page

Mentor:  Saurabh Shingte (svshingt@ncsu.edu)
Background: The student_task/list page is the page displayed to a student after logging in into expertiza. It has mainly two div(s), one to show the upcoming tasks along with some important information, another div is to display all the assignments and their information in which the student is participating. You should modify the view to remove extraneous information and make it clearer and more concise. 
●	You should consider the cases where a student might be enrolled in assignments from more than one course. In this case, assignments should be grouped by course, with the course name given before the listing of the first assignment. (This allows for the column for course to be removed, making the display more compact.  
●	In general, no column needs to be shown if there are no values in it.  This would apply to “Badges” if no assignments in the list contain badges.)  
●	Also, it doesn’t make sense to have a column for Review Grade, and not for the grade for submitted work (“Submission Grade”).  
You’re also expected to write tests (maybe using capybara) to check the consistency of the page.
