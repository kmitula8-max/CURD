<img width="1671" height="941" alt="image" src="https://github.com/user-attachments/assets/97d580b0-07cf-4ccc-a64b-373779f042d4" /># EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:17/10/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## HTML PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>FWAD Project</title>
</head>
<body>

    <h1 align="center">Churn Rate Calculator</h1>
    <br>

    <h2 align="center">Mitula.K (26005747)</h2>

    <form method="post">
        {% csrf_token %}

        <label>Initial Customers Count:</label>
        <input type="number" name="InitCust" value="{{ICC}}">
        <br><br>

        <label>Customers Lost Count:</label>
        <input type="number" name="CustLost" value="{{CLC}}">
        <br><br>

        <input type="submit" value="Calculate">
        <br><br>

        <label><b>Churn Rate:</b></label>
        <input type="text" value="{{churn_rate}}" readonly>
    </form>

</body>
</html>
```
## PYTHON CODE
```
ICC = ''
CLC = ''
churn_rate = ''
error = ''

if request.method == 'POST':

    try:
        ICC = int(request.POST.get('InitCust', '0'))
        CLC = int(request.POST.get('CustLost', '0'))

        if ICC > 0 and 0 <= CLC <= ICC:
            churn_rate = round((CLC * 100) / ICC, 2)
            print("Customers Lost Count =", CLC)
            print("Initial Customers Count =", ICC)
            print("Churn Rate =", churn_rate)

        else:
            error = "Enter valid customer counts."

    except ValueError:
        error = "Enter valid numbers."

return render(request, 'myapp/math.html', {
    'ICC': ICC,
    'CLC': CLC,
    'churn_rate': churn_rate,
    'error': error
})
## OUTPUT
<img width="1600" height="901" alt="Image 2026-12-11 at 22 29 00" src="https://github.com/user-attachments/assets/f246c8e0-3238-4465-b0d7-e72e21753111"/img>




## RESULT
A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


