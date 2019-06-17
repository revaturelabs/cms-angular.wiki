The Content Creator allows for individuals to links to and information about programming examples or documentation. Such content is associated with Modules, or subjects, that relate to it: "CSS", "HTML", "Java", etc.

### Title

A meaningful title for the piece of content. Can be anything but cannot be blank.

### URL

URLs must start with protocol (http(s) or ftp) else links will attempt to route to CMSForce server. Thus, regex is enforced that disallows URLs without such protocol prefixes.

### Subjects

Modules/subjects are loaded on page start. User will only be able to submit content if at least 1 subject loads. User types in partial or full subject name, and can click on subject or press enter to add subject as a search filter. More than 1 subject may be chosen, but there must be at least 1 or else content may not be submitted.

### Description

A meaningful explanation of the content to be created. Optional

### Format

The format indicating what kind of content is referenced. Currently there is only 2 formats to pick from: Code or Document. More can be added by simply adding a string to the format array in the Content-Creator component; radio buttons and values are automatically constructed in the HTML, one for each string in the array.

### Submit

All fields must be filled, with exception of description. URL must be properly formatted as checked via the url regex.