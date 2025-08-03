## Creating an Application

Here we will create a simple todo application.

```bash
clails.ros new todoapp
```

Executing this command creates an application in the current directory.
After creating the application, move to that directory.

```bash
cd todoapp
```

### options

The options that can be specified with `new` are as follows:


#### -p _pathname_ | --path _pathname_

Specifies the directory where the application will be created.
If not specified, the application will be created in the current directory.

#### -d _database_ | --database _database_

Specifies the database to use.
The following three options can be specified for _database_:

- `sqlite3`
- `mysql`
- `postgresql`

If not specified, `sqlite3` is used by default.


## Creating the Database

Execute `create database` to create the database.

```bash
clails.ros db create
```

When using sqlite3, the database file is created under the `tmp` directory.


## Initial Display

Generate all necessary model, view, controller, and migration files for the application at once.

```bash
clails.ros generate scaffold todo
```

Executing this command generates the following files:

```
- app/controllers/todo-controller.lisp
- app/models/todo.lisp
- app/views/todo/delete.html
- app/views/todo/edit.html
- app/views/todo/new.html
- app/views/todo/show.html
- db/migrate/yyyymmddhhmmss_todo.lisp
```

### migration

Edit `db/migrate/yyyymmddhhmmss_todo.lisp` to create the `todo` table.
The `todo` table should be able to store the subject and whether it is completed.
Also, create an index on the subject to make searching for `todo` items easier.


```common-lisp
; -*- mode: lisp -*-
(in-package #:todoapp/db)

(defmigration "todo"
  (:up #'(lambda (connection)
           (create-table connection :table "todo"
                                    :columns '(("title" :type :string
                                                        :not-null t)
                                               ("done" :type :boolean
                                                       :default-value 0)))
           (add-index connection :table "todo"
                                 :index "idx-title"
                                 :columns '("title")))
   :down #'(lambda (connection)
             (drop-table connection :table "todo"))))
```

Let's apply the created migration file.

```bash
clails.ros db migrate up
```

### model

Add a function to the model to retrieve `todo` items stored in the database.

```common-lisp
; -*- mode: lisp -*-
(in-package #:cl-user)
(defpackage #:todoapp/models/todo
  (:use #:cl
        #:clails/model/base-model
        #:clails/model/query)
  (:export #:<todo>
           #:show-all))

(in-package #:todoapp/models/todo)

(defmodel <todo> (<base-model>)
  (:table "todo"))

(defun show-all ()
  (select '<todo> :order-by '((id :desc))))
```

Add the `show-all` function and add it to `export` so it can be referenced from other packages.


### controller

First, add a slot to the controller to hold records.

```common-lisp
(defclass <todo-controller> (<web-controller>)
  ((records :accessor records)))
```

Add processing to retrieve records from the `todo` table and set them in the controller to the `do-get` method.

```common-lisp
(defmethod do-get ((controller <todo-controller>))
  (setf (records controller) (show-all))
  (set-view controller "todo/show.html"))
```

Here is the completed controller.


```common-lisp
; -*- mode: lisp -*-
(in-package #:cl-user)
(defpackage #:todoapp/controllers/todo-controller
  (:use #:cl
        #:clails/controller/base-controller)
  (:import-from #:todoapp/models/todo
                #:show-all)
  (:import-from #:clails/model/base-model
                #:ref)
  (:import-from #:clails/helper/date-helper
                #:view/datetime)
  (:import-from #:todoapp/models/todo
                #:show-all)
  (:export #:<todo-controller>))

(in-package #:todoapp/controllers/todo-controller)

(defclass <todo-controller> (<web-controller>)
  ((records :accessor records)))


(defmethod do-get ((controller <todo-controller>))
  (setf (records controller) (show-all))
  (set-view controller "todo/show.html"))

;(defmethod do-post ((controller <todo-controller>))
;  (set- view controller "todo/new.html"))

;(defmethod do-put ((controller <todo-controller>))
;  (set-view controller "todo/edit.html"))

;(defmethod do-delete ((controller <todo-controller>))
;  (set-view controller "todo/delete.html"))
```

### view

Display the records set in the controller.
Edit `app/views/todo/show.html`.


```html
<% in-package :todoapp/controllers/todo-controller %>
<html>
<head>
  <meta charset="utf-8">
  <title>todo</title>
</head>
<body>
  <h1>todo</h1>

  <table border="1">
    <thead>
      <tr>
        <th>id</th>
        <th>title</th>
        <th>created_at</th>
        <th>updated_at</th>
        <th>done?</th>
      </tr>
    </thead>
      <% loop for r in (records (@ controller)) do %>
        <tr>
          <td><%= (write-to-string (ref r :id)) %></td>
          <td><%= (ref r :title) %></td>
          <td><%= (view/datetime (ref r :created-at)) %></td>
          <td><%= (view/datetime (ref r :updated-at)) %></td>
          <td><%= (if (ref r :done) "done" "") %></td>
        </tr>
      <% end %>
    <tbody>
    </tbody>
  </table>

</body>
</html>
```

### run server

Let's run what we've created so far.

```bash
clails.ros server
```

Access http://localhost:5000/todo

and the following screen will be displayed.

![](https://github.com/tamurashingo/clails/wiki/images/create-todo-application/todo-initial.png)


## Creating TODOs

Now that we can display TODOs, let's add functionality to create TODOs.

### view

Create a form that `POST`s to `/todo`.
Continue editing `app/views/todo/show.html` and add the following code.

```html
<h1>add your task</h1>
<form action="/todo" method="POST">
  <label for="name">task</label>
  <input type="text" name="name" id="name" required />
  <input type="submit" value="add" />
</form>
```

### model

Add processing to create a todo record with the specified subject.
Don't forget to add it to `export`.

```common-lisp
(defun add-task (taskname)
  (save (make-record '<todo> :title taskname)))
```

### controller

Create `do-post` and register the specified task name.

```common-lisp
(defmethod do-post ((controller <todo-controller>))
  (add-task (gethash "name" (params controller)))
  (setf (records controller) (show-all))
  (set-view controller "todo/show.html"))
```

The parameters specified in the form are set in a *hash-table*, so use `gethash` to retrieve them.
Don't forget to add `todoapp/models/todo:add-task` to `import-from` so it can be called.

### run server

Access http://localhost:5000/todo

and you'll see that a form for registering tasks has been added.


![](https://github.com/tamurashingo/clails/wiki/images/create-todo-application/todo-add.png)

Enter a task name, press the add button, and confirm that a record has been added to the todo.


## Completing TODOs

We'll modify it so that each displayed todo can be updated to a completed state.

### view

In the `done?` section, display a button to complete the task if it's not yet completed.
Rewrite the table tag as follows:

```html
  <table border="1">
    <thead>
      <tr>
        <th>id</th>
        <th>title</th>
        <th>created_at</th>
        <th>updated_at</th>
        <th>done?</th>
      </tr>
    </thead>
      <% loop for r in (records (@ controller)) do %>
        <tr>
          <td><%= (write-to-string (ref r :id)) %></td>
          <td><%= (ref r :title) %></td>
          <td><%= (view/datetime (ref r :created-at)) %></td>
          <td><%= (view/datetime (ref r :updated-at)) %></td>
          <td><% if (ref r :done) %>
                done
              <% else %>
                <form action="/todo/<%= (write-to-string (ref r :id)) %>" method="POST">
                  <input type="hidden" name="_method" value="PUT" />
                  <input type="submit" value="done" />
                </form>
              <% end %>
          </td>
        </tr>
      <% end %>
    <tbody>
    </tbody>
  </table>
```

### model

Add a method to update the done value.
Don't forget to export it.

```comon-lisp
(defun done-task (task-id)
  (let ((todo (select '<todo> :where `(= id ,task-id))))
    (setf (ref todo :done) t)
    (save todo)))
```


### controller

Create a new controller for updates.
Add to the existing `todo-controller.lisp`.

```common-lisp
(defclass <todo-update-controller> (<web-controller>)
  ((records :accessor records)))

(defmethod do-put ((controller <todo-update-controller>))
  (done-task (gethash "id" (params controller)))
  (set-redirect controller "/todo"))
```

The final `set-redirect` redirects to `http://localhost:5000/todo` to avoid the URL becoming `http://localhost:5000/todo/1` when POSTing.


> [!NOTE]
> The server returns a 302, and the browser performs the redirect.


Add settings to the routing table so that the added controller can be called when accessing `/todo/:id`.

Add to `app/config/environment.lisp`.

```common-lisp
(push '(:path "/todo/:id"
        :controller "todoapp/controllers/todo-controller:<todo-update-controller>")
      clails/environment:*routing-tables*)
```

### run !!

Start the application and confirm that you can add and complete todos.

```bash
clails.ros server
```

![](https://github.com/tamurashingo/clails/wiki/images/create-todo-application/todo-add-button.png)

A button has been added, and

![](https://github.com/tamurashingo/clails/wiki/images/create-todo-application/todo-upd-status.png)

you can confirm that done is updated when the button is pressed.

## Adding More Features

Let's make it possible to display the date and time when done was pressed.

### migration

Create a migration file and add a column.

```
clails.ros generate migration add-done-datetime
```

A file called `db/migrate/20250803134055_add-done-datetime.lisp` will be generated, so write the DDL for adding the column.

```common-lisp
; -*- mode: lisp -*-
(in-package #:todoapp/db)

(defmigration "add-done-datetime"
  (:up #'(lambda (connection)
           (add-column connection :table "todo"
                                  :columns '(("done-at" :type :datetime
                                                        :not-null nil))))
   :down #'(lambda (connection)
             (drop-column connection :table "todo"
                                     :column "done-at"))))
```

Once the file is created, add the column.

```bash
clails.ros db migrate up
```

### model

Write the processing for the added column in the model.

When setting to `done`, also set the current date and time.

```common-lisp
(defun done-task (task-id)
  (let ((todo (car (select '<todo> :where `(= id ,task-id)))))
    (setf (ref todo :done) t
          (ref todo :done-at) (clails/util:now))
    (save todo)))
```

`show-all` retrieves all columns of the specified table, so no changes are needed.

`add-task` sets `done-at` to `null`, so no changes are needed.


### view

Display the added `done-at`.

```html
<% in-package :todoapp/controllers/todo-controller %>
<html>
<head>
  <meta charset="utf-8">
  <title>todo</title>
</head>
<body>
  <h1>todo</h1>

  <table border="1">
    <thead>
      <tr>
        <th>id</th>
        <th>title</th>
        <th>created_at</th>
        <th>updated_at</th>
        <th>done?</th>
        <th>done_at</th>
      </tr>
    </thead>
      <% loop for r in (records (@ controller)) do %>
        <tr>
          <td><%= (write-to-string (ref r :id)) %></td>
          <td><%= (ref r :title) %></td>
          <td><%= (view/datetime (ref r :created-at)) %></td>
          <td><%= (view/datetime (ref r :updated-at)) %></td>
          <td><% if (ref r :done) %>
                done
              <% else %>
                <form action="/todo/<%= (write-to-string (ref r :id)) %>" method="POST">
                  <input type="hidden" name="_method" value="PUT" />
                  <input type="submit" value="done" />
                </form>
              <% end %>
          </td>
          <td><%= (view/datetime (ref r :done-at)) %></td>
        </tr>
      <% end %>
    <tbody>
    </tbody>
  </table>

  <h1>add your task</h1>
  <form action="/todo" method="POST">
    <label for="name">task</label>
    <input type="text" name="name" id="name" required />
    <input type="submit" value="add" />
  </form>

</body>
</html>
```

### run !!

Execute.

![](https://github.com/tamurashingo/clails/wiki/images/create-todo-application/todo-add-column.png)

Confirm that the column has been added.

Press the `done` button to confirm that the date and time are entered in `done_at`.

![](https://github.com/tamurashingo/clails/wiki/images/create-todo-application/todo-add-column-done.png)


### Handling Already Completed Records

Update records that are already done.

```bash
clails.ros generate migration update-done-datetime
```

Create a migration file and update the records.

```common-lisp
; -*- mode: lisp -*-
(in-package #:todoapp/db)

(defmigration "update-done-datetime"
  (:up #'(lambda (connection)
           (let ((records (clails/model/query:select 'todoapp/models/todo:<todo> :where '(and (= done 1)
                                                                                              (null done-at))
                                                                                 :connection connection)))
(format t "records: ~S~%" records)
             (loop for r in records
                   for idx from 0
                   do (let ((updated-at (clails/model/base-model:ref r :updated-at)))
                        (format t "before r:~A~%" r)
                        (setf (clails/model/base-model:ref r :done-at) updated-at)
                        (format t "after  r:~A~%" r)
                        (clails/model/query:save r :connection connection)))))
   :down #'(lambda (connection)
             ;;
             nil)))
```

For clarity, we format before and after the update.

Apply this migration.

```bash
clails.ros db migrate up
```

Open `http://localhost:5000/todo` and you can confirm that `done_at` has been updated. (`updated_at` is also updated, but this is by design. If you want to update `done_at` without updating `updated_at`, you currently need to update directly with `SQL`.)

![](https://github.com/tamurashingo/clails/wiki/images/create-todo-application/todo-upd-doneat.png)

