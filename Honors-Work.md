The following code was created in order to fulfill the role of an Honors addition to this project. 
This code is used to allow the user to add skills to the dev profile by completing a form on the dev page.

```html
<h2>Add a Skill</h2>

<form id="skillForm" class="mb-4">
    <label class="form-label">Skill Title:</label>
    <input type="text" id="skillTitle" class="form-control" required>

    <label class="form-label mt-2">Years Experience:</label>
    <input type="number" id="skillYears" class="form-control" min="0" required>

    <button type="submit" class="btn btn-success mt-3">Add Skill:</button>
</form>
```
```js
 document.getElementById("skillForm").addEventListener("submit", function (e) {
        e.preventDefault();

        const title = document.getElementById("skillTitle").value;
        const years = document.getElementById("skillYears").value;

        const newSkill = { title, years };

        // Save to localStorage
        const stored = JSON.parse(localStorage.getItem("userSkills")) || [];
        stored.push(newSkill);
        localStorage.setItem("userSkills", JSON.stringify(stored));

        // Reload displayed skills
        loadSkills();

        // Clear form fields
        this.reset();
    });
```
Code work was determined by the following brainstorming image:
![honorsBrainstormImage](https://github.com/user-attachments/assets/ffcc464c-2fa9-45f1-ae44-245d6d247ca4)
