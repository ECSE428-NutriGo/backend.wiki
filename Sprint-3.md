[remove existing user](#remove-user)

[add food item to meal](#add-fooditem)

[query meals by fooditem](#query-by-fi)

[query meals by macronutrients](#query-by-mn)

[edit date & time of meal entry](#query-by-mn)

[query meal entries by macronutrients](#query-entries-by-mn)

<h2 id="remove-user">/profile/lockout/ DELETE</h2>

<h3>DELETE</h3>
Remove an existing user

```javascript
// Request
{
    "email:" "user.to.delete@aol.com"
}

// Response
{
    "message": "User user.to.delete@aol.com is deleted"
}

```