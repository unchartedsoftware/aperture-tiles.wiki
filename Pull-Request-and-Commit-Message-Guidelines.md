## Pull Request

Pull Request logs on GitHub are used to generate the change log, and provide historical records of the changes made to the system.  To that end, we standardize the information we include to simplify parsing and provide baseline change detail.  

### Format
The format is as follows:

PR Subject:

```[issue reference(s)][component][type][optional other tags] short description```

PR Description:

```detailed description```

### Subject Details
**Issue Reference(s)**

The issue(s) this PR addresses, formatted such that GitHub recognizes them as links (see https://guides.github.com/features/mastering-markdown/#GitHub-flavored-markdown)

**Type**

The type field is used to capture the nature of the change.  The following values are valid:
* ```feature``` - new features not already present
* ```fix``` - fixes to already present features
* ```doc``` - documentation changes
* ```style``` - formatting, missing semi colons, etc.
* ```refactor``` - code cleanup
* ```test``` - adding / updating tests
* ```maintenance``` - general maintenance tasks

**Component**

The component is the portion of the software a given change impacts:
* ```server``` - tile server and libraries
* ```client``` - client side libraries and application code
* ```tiling``` - tile generation code
* ```examples``` - example source code
* ```build``` - build system / deployment code

**Other Tags**

Tags to add additional information not capture by type or component.
* ```NOLOG``` - never included in any logs

**Short Description:**

One line overview of the changes the PR encompasses.  Will be extracted into the change log so should be structured with that in mind.

### Description Details:
Expands on the subject, providing the context  for the commits associated with the PR. This section should also reference any PRs and issues that are relevant beyond that included in the subject, again using appropriate formatting.

### Examples

Subject:

```[#4934][server][feature] GPU rendered heatmap support```

Description:

```Adds a new renderer to the server that uses the GPU to draw the tile contents into an offscreen buffer.  A subsequent pull request will be issued to integrate this functionality into the twitter topics client example.```

***

Subject:

```[#1001][tiling][fix][NOLOG] Remove redundant avg range check```

Description:

```Removes a redundant range check from the average double analytic.  This wasn't impacting performance in any noticeable way, but was unneccesary clutter.```

## Commit Messages

Git convention is to format messages as such:

```
<subject>
<blank line>
<description>
```

**Subject:**

One line description of change suitable for display via ```git log```.  Suggested soft limit of 50 characters since that is what git log will display without truncating, and many other tools are built around this assumption.

**Description:**

Multiline.  Details providing motivation for change, contrasts with previous behavior.  Should include references back to relevant issues using appropriate GitHub linking markdown syntax.

**Example:**

```
remove log message generating exceptions

Refs #1863. Debug logs referencing legend contents generate exceptions due to a 
race condition tied to legend state fetch latency.  Moving the logs to the receiving 
handler dumps state but doesn’t cause exceptions.
```
