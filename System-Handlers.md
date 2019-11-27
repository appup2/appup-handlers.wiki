<h2 id="form">Form</h2>
<h3>Appup_form_set_fields:</h3>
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
<h3>Appup_form_load: </h3>
<h3>Populates Form data based on Id.</h3>
<ul>
<li>The REST url to fetch data is obtained from Form builder <strong>edit
</strong>key.
<li>Id can be taken from route (:id) or appup global object ([component ref].id)
<li>If id found, opens the form with prefilled values, else opens the new form
<li>Should use Ajax_get handler
</li>
</ul>
<p>
 Params: none
</p>
<h3>Appup_form_submit:</h3>
<ul>
<li>Insert/update based on Id.
<li>To populate back the reference collection, <strong>get</strong> key is used.
<li>Form data is shared across handlers using ui.form
<li>Should use multiple handlers ( Form_validate, Ajax_insert/update, Ajax_get,
Copy_save, Navigate)
</li>
</ul>
<p>
Params :
</p>
<ul>
<li>parent_ref : Reference of helper(i.e., table) where data to be reflected
after save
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
<h3>Appup_form_validate</h3>
<ul>
<li>Validates the current form
</li>
</ul>
<p>
Params: none
</p>
<h3>Appup_clear_form_fields</h3>
<ul>
<li>It clears the current form fields using id given in the id prop of form
helper
</li>
</ul>
<p>
Params : none
</p>
<h2 id="modal">Modal</h2>
<h3>Appup_modal_load:</h3>
<ul>
<li>To open the helper in a modal.
</li>
</ul>
<p>
Params: json
</p>
<ul>
<li>* parent_ref: Parent helper reference(i.e., table or card) to which the data
has to get reflected
<li>* modal_helper: helper that is to be opened in modal(ex: form)
<li>* title: Title of the modal ( Dynamic Value )  eg: {{title}}
<li>cdata: json(eg:[{form_field_name:
"job_id",item_id_key:"id"},{form_field_name: "job_id",item_id:"7"}] i.e.,
form_field_name is field name in the form and item_id_key is the field_name in
the row item clicked and item_id is a static value)
<li>button_label: To change ok button name of the modal dynamically(i.e., while
adding ADD and while update SAVE)
<li>button_id : id of the button in form helper(i.e., modal_helper)
<li>Id_data:if you want to pass the parent page id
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
   <td>Parent helper reference(i.e., table or card) to which the data has to get
reflected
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
   <td>To assign custom_data to form fields that might be data of row item
clicked or static data
   </td>
   <td>NA
   </td>
   <td>[{form_field_name: "job_id",item_id_key:"id"},{form_field_name:
"job_id",item_id:"7"}] i.e., form_field_name is field name in the form and
item_id_key is the field_name in the row item clicked and item_id is a static
value
   </td>
  </tr>
  <tr>
   <td>button_label
   </td>
   <td>To change ok button name of the modal dynamically(i.e., while adding ADD
and while update SAVE)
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
  <tr>
   <td>id_data
   </td>
   <td>Id of parent table
   </td>
   <td>NA
   </td>
   <td>{"id_data":"APPUP.helpers.slideout_parent_id"}
   </td>
  </tr>
</table>
<p>
* - Mandatory
</p>
<h3>Appup_modal_load_related:</h3>
<ul>
<li>Loads Related Form ( Ex: New Job for Candidate Table )
</li>
</ul>
<h2 id="ajax">Ajax</h2>
<h3>Appup_ajax</h3>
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
<h3>Appup_ajax_get: </h3>
<ul>
<li>Fetch data.
<li>Response_data is stored in ui.map.get_resonse,so, it is available across
chain of handlers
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
<h3>Appup_ajax_update: </h3>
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
<h3>Appup_ajax_delete:</h3>
<p>
Params :
</p>
<ul>
<li>parent_ref : reference of the helper to which data has to get reflected
<li>delete_url : trigger expression to delete the record(ex: department)
<li>delete_key : key name in the item with which record should be
deleted(default is id)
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
   <td>delete_url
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
<h3>Appup_ajax_post:</h3>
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
<h2 id="misc">MISC</h2>
<h3>Appup_navigate:</h3>
<p>
Params :
</p>
<ul>
<li>navigate_url : navigate url
<li>routekey_obj:its an object(key:which is exist in navigate url,value:which
value to be append to that key)
<li>
</li>
</ul>
<p>
If url exists, then it navigates to that url. Else it navigates to previous page
in the history
</p>
<p>
Example:-
</p>
<p>
{"navigate_url":"url/routeKey1/routeKey2","routekey_obj":{"routeKey1":"CLOUD_ID","routeKey2":"ID"}}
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
<h3>Appup_alert_confirm:</h3>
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
Title: Title of the modal
</p>
<h3>Appup_copy_Save</h3>
<ul>
<li>Copies data to parent_ref
<li>It will search for id of data in the parent_ref’s collection data, if id
found, will replace that object, else appends the data to the parent
collection_data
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
<h3>Appup_filters</h3>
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
<li>parent_ref : reference of the table helper to which filtered data to be
reflected
<ul>
<li>filter_method : save/apply
<table>
  <tr>
   <td>
<strong>Param</strong>
</li>
</ul>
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
<h3>Appup_Show_slideout_route</h3>
<ul>
<li>It appends the child route to parent route to open the slideout
<li>It sets id globally as APPUP.helpers.slideout_parent_id to access that id
later if required
</li>
</ul>
<p>
Params
</p>
<ul>
<li>Slideout_url : page url of child
</li>
</ul>
<h3>Appup_simple_filter</h3>
<ul>
<li>It filter the collection data based on the selected filter condition
<li>It appends the selected filter condition to the url of the parent to fetch
the filtered data
</li>
</ul>
<p>
Params
</p>
<ul>
<li>parent_ref : Reference of parent (i.e., collection_table or collection_card)
<li>url : url given in parent helper (ex:
<code>https://handlerstest.appup.cloud/v2/project?where=</code>)
</li>
</ul>
<h3>Appup_simple_search</h3>
<ul>
<li>It is used to search fields in the list card
<li>It forms the search condition for the fields given and append that condition
to url
<li>Assign the formed url to parent using its reference
</li>
</ul>
<p>
Params
</p>
<ul>
<li>parent_ref : Reference of parent( i.e., collection_table or collection_card)
<li>url : url of the parent table (ex:
<code>https://handlerstest.appup.cloud/v2/project?where=</code>)
<li>search_fields : array of fields to be searched in the parent (ex:
[name,created_by])
</li>
</ul>
<h3>Appup_Calendar</h3>
<ul>
<li>It is used to get data for calendar helper, In preload only we should have
to call this handler.
<li>It is also used for calendar search ( for this use Appup_simple_search and
pass that handler params).
</li>
</ul>
<p>
Params
</p>
<ul>
<li>parent_ref :pass  calendar helper ref.
<li> table: pass table name to fetch data for calendar helper.
<li>name_column:pass the column name of db  (like display name on calendar,event
name)
<li>date_column:pass the date column of db (like event should be display on
which date)
</li>
</ul>
<h3>Appup_hide_show</h3>
<ul>
<li>It is used to enable or disable the button’s, form helper.
<li>And also it is going to display the count i.e.., how many items are selected
in UI.
</li>
</ul>
<p>
Params:-
</p>
<ul>
<li>parent_ref: Reference of parent( i.e., Form helper ref  or button id).
<li>show_data: Reference of div i.e..,div  id to display count.
<li>url: url given in parent helper i.e., pass the Table name.
</li>
</ul>
<p>
Json format:-
</p>
<p>
{"parent_ref":["bulkOptionsRef","trash_id"],"url":"page_cms_table","show_data":"countdisplay"}
</p>
<h3>Appup_integration</h3>
<ul>
<li>It is used for vertical bar helper preload data and vertical bar filter
data.
</li>
</ul>
<p>
Params:-
</p>
<ul>
<li>parent_ref : Reference of parent
<p>
    -  i.e., for vertical bar preload event of pass vertical bar helper ref
</p>
</li>
</ul>
<p>
            -  for vertical bar item click event and category click event pass
grouped cards ref.
</p>
<ul>
<li>table: pass table name
<li>category_column_name: pass name of category column
<li>item_column_name: pass name of item column
<li>icon_cloumn_name:pass  name of icon column
</li>
</ul>