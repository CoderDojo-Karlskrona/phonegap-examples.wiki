Welcome to the phonegap-examples wiki!



### Skapa en ny todo 
```javascript
    function createNewToDo() {
                // prompt the user to enter to-do
                var todoText = prompt("To-Do","");
                if(todoText === null) {
                    return;
                }

                if (todoText == "") {
                    alert("To-Do can't be empty!");
                }
                else {   
                    var newTodo = new ToDo(todoText);
                    todoArray.push(newTodo);
                    renderTableOfTodos();
                } 
            }

```


### Visa en todo
```javascript
            function viewSelectedRow(todoTextField) {
                alert(todoTextField.value);
            }

```
### Ta bort en todo
```javascript
 function deleteTodo(todo) {
                todoArray = todoArray.filter(function(td){
                    return todo.getText() !== td.getText();
                });
                renderTableOfTodos();
                saveToDoList();
            }
```