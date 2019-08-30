
Form
Form_set_fields:
Form_load: 
Form_submit:
Form_validate
Modal
Modal_load:
Modal_load_related:
Ajax
Ajax
Ajax_get:
Ajax_update:
Ajax_delete:
Ajax_insert:
MISC
Navigate:
Alert_confirm:
Copy_Save


Form

Form_set_fields:

Gets Form JSON from UI_JSON and sets to Form helper.
fields-url prop of form builder will append additional fields dynamically.

Params: none
 


Form_load: 
Populates Form data based on Id.

The REST url to fetch data is obtained from Form builder edit key.
Id can be taken from route (:id) or appup global object ([component ref].id)
If id found, opens the form with prefilled values, else opens the new form
Should use Ajax_get handler

 Params: none



Form_submit:

Insert/update based on Id.
To populate back the reference collection, get key is used.
Form data is shared across handlers using ui.form
Should use multiple handlers ( Form_validate, Ajax_insert/update, Ajax_get, Copy_save, Navigate) 

Params : 
helper_ref : Reference of helper(i.e., table) where data to be reflected after save
validate : yes/no (default yes) validates the form input fields


Form_validate

Validates the current form

Params: none


Modal
Modal_load:

To open the helper in a modal.

Params: json
* parent_ref: Parent helper reference(i.e., table or card) to which the data has to get reflected
* modal_helper: helper that is to be opened in modal(ex: form)
* title: Title of the modal ( Dynamic Value )  eg: {{title}}
cdata: json(eg:[{form_field_name: "job_id",item_id_key:"id"},{form_field_name: "job_id",item_id:"7"}] i.e., form_field_name is field name in the form and item_id_key is the field_name in the row item clicked and item_id is a static value)
button_name: To change ok button name of the modal dynamically(i.e., while adding ADD and while update SAVE)
button_id : id of the button in form helper(i.e., modal_helper)
* - Mandatory

Modal_load_related:

Loads Related Form ( Ex: New Job for Candidate Table )
Ajax

Ajax

Calls individual handlers based on type, Get/Put/Post/Delete. 
Copy_save is called


Params: 

helper_ref : reference of the helper to get reflected after update.
data: Data to be updated.
id: Value Ref to be updated.
method : delete/put/post/get
url : rest expression of update 


Ajax_get: 

Fetch data.

Params

url : url expression.
Ajax_update: 

Params: 
helper_ref : reference of the helper to get reflected after update.
url : url expression
id: Value Ref to be updated.
data: Data to be updated.


Ajax_delete:


Params : 
helper_ref : reference of the helper to which data has to get reflected
url : trigger expression to delete the record(ex: department/{id})
delete_key : key name in the item with which record should be deleted(default is id)


Ajax_insert:


Params: 
helper_ref : reference of the helper to be reflected after update.
url : url expression
data: Data to be inserted.

MISC
Navigate:
Params : 
url : navigate url

If url exists, then it navigates to that url. Else it navigates to back page in the history 


Alert_confirm:

Ok/Cancel confirmation handler.
On Ok - next handler is executed.
On Cancel - execution stops.

Params:

Message: Message to be printed in the modal body
Title: 




Copy_Save

Copies data to helper_ref

Params

 helper_ref, data, id
helper_ref : reference of the helper to which data has to be updated


Filters
Applies filters to the list based on selected filter conditions
It stores filter_data_model globally which uses while saving filter

Params
filter_ref : reference of filter helper
helper_ref : reference of the table helper to which filtered data 
filter_method : save/apply

