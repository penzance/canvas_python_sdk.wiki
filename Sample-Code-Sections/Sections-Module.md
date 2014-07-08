The Sections module has functions that correspond to what's described in the [Canvas API Doc] (https://canvas.instructure.com/doc/api/sections.html).  Below, we'll see how to make some calls within this module.

NOTE: Refer to the [RequestContext](The-RequestContext) doc for details on how to set up a RequestContext, which is required for all method calls.

## List course sections

To obtain and print a list of the sections for a given course:

```python
from canvas_sdk.methods import sections

request_context = ...  # Create or retrieve a stored one
course_id = 1234  # Replace with a real course id
section_list = sections.list_course_sections(request_context, course_id)
print "section list data is %s" % section_list.json()
```

To include the set of students within a list of sections:

```python
from canvas_sdk.methods import sections

request_context = ...  # Create or retrieve a stored one
course_id = 1234  # Replace with a real course id
section_list = sections.list_course_sections(request_context, course_id, include='students')
# Collect all sections with students
sections_with_students = [section for sections in section_list.json() if len(section['students']) > 0]
print "sections with student data are %s" % sections_with_students
```
