<h1 id="form">Form</h1>


<h2>Appup_form_set_fields:</h2>


<ul>

<li>Gets Form JSON from UI_JSON and sets to Form helper.

<li>fields-url prop of form builder will append additional fields dynamically.
</li>
</ul>
<p>
Params: none
</p>
<p>
 append_fields_url: To get fields from url and append them to form fields
</p>

<table>
  <tr>
   <td><strong>Param</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>append_fields_url
   </td>
   <td>To get fields from db and append them to form fields
   </td>
   <td>NA
   </td>
   <td>clouddb/_db/PLUGINS/{{route.params.id}}
   </td>
  </tr>
</table>


<h2>Appup_form_load: </h2>


<h2>Populates Form data based on Id.</h2>


<ul>

<li>The REST url to fetch data is obtained from Form builder <strong>edit </strong>key.

<li>Id can be taken from route (:id) or appup global object ([component ref].id)

<li>If id found, opens the form with prefilled values, else opens the new form

<li>Should use Ajax_get handler
</li>
</ul>
<p>
 Params: none
</p>
<h2>Appup_form_submit:</h2>


<ul>

<li>Insert/update based on Id.

<li>To populate back the reference collection, <strong>get</strong> key is used.

<li>Form data is shared across handlers using ui.form

<li>Should use multiple handlers ( Form_validate, Ajax_insert/update, Ajax_get, Copy_save, Navigate) 
</li>
</ul>
<p>
Params : 
</p>
<ul>

<li>parent_ref : Reference of helper(i.e., table) where data to be reflected after save

<li>validate : yes/no (default yes) validates the form input fields
</li>
</ul>

<table>
  <tr>
   <td><strong>Param</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>parent_ref
   </td>
   <td>Reference of helper(i.e., table) where data to be reflected after save
   </td>
   <td>NA
   </td>
   <td>parent_ref:tableref
   </td>
  </tr>
  <tr>
   <td>validate
   </td>
   <td>yes/no validates the form input fields
   </td>
   <td>yes
   </td>
   <td>validate:no
   </td>
  </tr>
</table>


<h2>Appup_form_validate</h2>


<ul>

<li>Validates the current form
</li>
</ul>
<p>
Params: none
</p>
<h1 id="modal">Modal</h1>


<h2>Appup_modal_load:</h2>


<ul>

<li>To open the helper in a modal.
</li>
</ul>
<p>
Params: json
</p>
<ul>

<li>* parent_ref: Parent helper reference(i.e., table or card) to which the data has to get reflected

<li>* modal_helper: helper that is to be opened in modal(ex: form)

<li>* title: Title of the modal ( Dynamic Value )  eg: {{title}}

<li>cdata: json(eg:[{form_field_name: "job_id",item_id_key:"id"},{form_field_name: "job_id",item_id:"7"}] i.e., form_field_name is field name in the form and item_id_key is the field_name in the row item clicked and item_id is a static value)

<li>button_label: To change ok button name of the modal dynamically(i.e., while adding ADD and while update SAVE)

<li>button_id : id of the button in form helper(i.e., modal_helper)

<li>

<table>
  <tr>
   <td>
<strong>Param</strong>
</li>
</ul>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>parent_ref
   </td>
   <td>Parent helper reference(i.e., table or card) to which the data has to get reflected
   </td>
   <td>NA
   </td>
   <td>tableref
   </td>
  </tr>
  <tr>
   <td>modal_helper
   </td>
   <td>helper that is to be opened in modal(ex: form)
   </td>
   <td>NA
   </td>
   <td>form_helper_name
   </td>
  </tr>
  <tr>
   <td>title
   </td>
   <td>Title of the modal ( Dynamic Value )
   </td>
   <td>NA
   </td>
   <td>Add Category
   </td>
  </tr>
  <tr>
   <td>cdata
   </td>
   <td>To assign custom_data to form fields that might be data of row item clicked or static data
   </td>
   <td>NA
   </td>
   <td>[{form_field_name: "job_id",item_id_key:"id"},{form_field_name: "job_id",item_id:"7"}] i.e., form_field_name is field name in the form and item_id_key is the field_name in the row item clicked and item_id is a static value
   </td>
  </tr>
  <tr>
   <td>button_label
   </td>
   <td>To change ok button name of the modal dynamically(i.e., while adding ADD and while update SAVE)
   </td>
   <td>NA
   </td>
   <td>Save
   </td>
  </tr>
  <tr>
   <td>button_id
   </td>
   <td>id of the button in form helper(i.e., modal_helper)
   </td>
   <td>NA
   </td>
   <td>addprojectbutton
   </td>
  </tr>
</table>


<p>
* - Mandatory
</p>
<h2>Appup_modal_load_related:</h2>


<ul>

<li>Loads Related Form ( Ex: New Job for Candidate Table )
</li>
</ul>
<h1 id="ajax">Ajax</h1>


<h2>Appup_ajax</h2>


<ul>

<li>Calls individual handlers based on type, Get/Put/Post/Delete. 

<li>Copy_save is called
</li>
</ul>
<p>
Params: 
</p>
<p>
parent_ref : reference of the helper to get reflected after update.
</p>
<p>
data: Data to be updated.
</p>
<p>
id: Value Ref to be updated.
</p>
<p>
method : delete/put/post/get
</p>
<p>
url : rest expression of update 
</p>
<h2>Appup_ajax_get: </h2>


<ul>

<li>Fetch data.

<li>Response_data is stored in ui.map.get_resonse,so, it is available across chain of handlers

<li>
</li>
</ul>
<p>
Params
</p>
<p>
url : url expression to fetch data.
</p>
<p>
whereCon : where condition
</p>

<table>
  <tr>
   <td><strong>Param</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>url
   </td>
   <td>Url to fetch the data
<p>
(trigger expression or from keys of form helper)
   </td>
   <td>NA
   </td>
   <td>proect(trigger_expression)
   </td>
  </tr>
</table>


<h2>Appup_ajax_update: </h2>


<p>
Params: 
</p>
<ul>

<li>parent_ref : reference of the helper to get reflected after update.

<li>update_url : url expression

<li>id: Value Ref to be updated.

<li>update_data: Data to be updated.

<table>
  <tr>
   <td>
<strong>Param</strong>
</li>
</ul>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>parent_ref
   </td>
   <td>reference of the helper that is to be reflected after update
   </td>
   <td>NA
   </td>
   <td>tableref
   </td>
  </tr>
  <tr>
   <td>url
   </td>
   <td>url expression to update data
   </td>
   <td>NA
   </td>
   <td>project
   </td>
  </tr>
  <tr>
   <td>id
   </td>
   <td>id of data to be updated.
   </td>
   <td>NA
   </td>
   <td>3
   </td>
  </tr>
  <tr>
   <td>update_data
   </td>
   <td>Data to be updated
   </td>
   <td>NA
   </td>
   <td>{“is_active”:”1”}
   </td>
  </tr>
</table>


<h2>Appup_ajax_delete:</h2>


<p>
Params : 
</p>
<ul>

<li>parent_ref : reference of the helper to which data has to get reflected

<li>delete_url : trigger expression to delete the record(ex: department)

<li>delete_key : key name in the item with which record should be deleted(default is id)
</li>
</ul>

<table>
  <tr>
   <td><strong>Param</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>parent_ref
   </td>
   <td>reference of the helper to which data has to get reflected
   </td>
   <td>NA
   </td>
   <td>tableref
   </td>
  </tr>
  <tr>
   <td>url
   </td>
   <td>trigger expression to delete the record
   </td>
   <td>NA
   </td>
   <td>department/{id}
   </td>
  </tr>
  <tr>
   <td>delete_key
   </td>
   <td>key name in the item with which record should be deleted
   </td>
   <td>id
   </td>
   <td>department_id
   </td>
  </tr>
</table>


<h2>Appup_ajax_post:</h2>


<p>
Params: 
</p>
<ul>

<li>parent_ref : reference of the helper to be reflected after update.

<li>post_url : url expression

<li>data: Data to be inserted.
</li>
</ul>

<table>
  <tr>
   <td><strong>Param</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td> parent_ref
   </td>
   <td>reference of the helper to be reflected after update
   </td>
   <td>NA
   </td>
   <td>tableref
   </td>
  </tr>
  <tr>
   <td> url
   </td>
   <td>To fetch data
   </td>
   <td>NA
   </td>
   <td>project
   </td>
  </tr>
  <tr>
   <td> data
   </td>
   <td>Data to be inserted
   </td>
   <td>NA
   </td>
   <td>{“name”:”test”,”code”:”1234”}
   </td>
  </tr>
</table>


<h1 id="misc">MISC</h1>


<h2>Appup_navigate:</h2>


<p>
Params : 
</p>
<ul>

<li>navigate_url : navigate url
</li>
</ul>
<p>
If url exists, then it navigates to that url. Else it navigates to previous page in the history 
</p>

<table>
  <tr>
   <td><strong>Param</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>navigate_url
   </td>
   <td>to change route
   </td>
   <td>NA
   </td>
   <td>/list/project
   </td>
  </tr>
</table>


<h2>Appup_alert_confirm:</h2>


<ul>

<li>Ok/Cancel confirmation handler.

<li>On Ok - next handler is executed.

<li>On Cancel - execution stops.
</li>
</ul>
<p>
Params:
</p>
<p>
Message: Message to be printed in the modal body
</p>
<p>
Title: 
</p>
<h2>Appup_copy_Save</h2>


<ul>

<li>Copies data to parent_ref

<li>It will search for id of data in the parent_ref’s collection data, if id found, will replace that object, else appends the data to the parent collection_data
</li>
</ul>
<p>
Params:
</p>
<p>
 parent_ref, data, id
</p>
<ul>

<li>parent_ref : reference of the helper to which data has to be updated

<li>update_data: data to be appended or replaced 
</li>
</ul>

<table>
  <tr>
   <td><strong>Param</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>parent_ref
   </td>
   <td>reference of the helper to which data has to be updated
   </td>
   <td>NA
   </td>
   <td>tableref
   </td>
  </tr>
  <tr>
   <td>update_data
   </td>
   <td>Data to be replaced or appended to parent_data
   </td>
   <td>NA
   </td>
   <td>{“name”:”test”,
<p>
“id”:”12”}
   </td>
  </tr>
</table>


<h2>Appup_filters</h2>


<ul>

<li>Applies filters to the list based on selected filter conditions

<li>It stores filter_data_model globally which uses while saving filter
</li>
</ul>
<p>
Params
</p>
<ul>

<li>filter_ref : reference of filter helper

<li>parent_ref : reference of the table helper to which filtered data to be reflected

<li>filter_method : save/apply

<table>
  <tr>
   <td>
<strong>Param</strong>
</li>
</ul>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Default</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>filter_ref
   </td>
   <td>reference of filter helper
   </td>
   <td>NA
   </td>
   <td>projectfilterref
   </td>
  </tr>
  <tr>
   <td>parent_ref
   </td>
   <td>reference of the table helper to which filtered data to be reflected
   </td>
   <td>NA
   </td>
   <td>tableref
   </td>
  </tr>
  <tr>
   <td>filter_method
   </td>
   <td>To apply or save filter
   </td>
   <td>NA
   </td>
   <td>filter_method:apply
   </td>
  </tr>
</table>


<h2>Appup_Show_slideout_route</h2>


<ul>

<li>It appends the child route to parent route to open the slideout

<li>It sets id globally as APPUP.helpers.slideout_parent_id to access that id later if required
</li>
</ul>
<p>
Params
</p>
<ul>

<li>Sliideout_url : page url of child 