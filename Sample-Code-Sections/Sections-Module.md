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

## Create a section

To create a course section with optional SIS section id:

```python
from canvas_sdk.methods import sections

request_context = ...  # Create or retrieve a stored one
course_id = 1234  # Replace with a real course id
section_name = "My Test Section"
sis_id = "999-ABC-1"
new_section = sections.create_course_section(request_context, course_id, section_name, sis_section_id=sis_id)
print "new section was created as: %s" % new_section.json()
```


