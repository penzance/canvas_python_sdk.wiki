The Sections module has functions that correspond to what's described in the [Canvas API Doc] (https://canvas.instructure.com/doc/api/sections.html).  Below, we'll see how to make some calls within this module.

NOTE: Refer to the [RequestContext](The-RequestContext) doc for details on how to set up a RequestContext, which is required for all method calls.

## List course sections

To obtain a list of the sections for a given course:

```python
from canvas_sdk.methods import sections

request_context = ...  # Create or retrieve a stored one
course_id = 1234  # Replace with a real course id
section_list = sections.list_course_sections(request_context, course_id)

```