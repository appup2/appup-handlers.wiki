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
</li>
</ul>
<p>
Params:<br>
1.parsing:required if we need to parse the json data in response .
</p>
<p>
2.columns:which fields we want to parse from the response data.its an array.
</p>
<p>
Ex:
</p>
<p>
{<br>
“Parsing”:”required”,
</p>
<p>
“columns”:[“column1”,”column2”,...]
</p>
<p>
}
</p>
<p>
For Automation parent_ref and workflow_index need to be passed like JSON object
</p>
<p>
ex:{“parent_ref”:”helperef”,”workflow_index”:”2”}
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
<li>item_key:it’s default id. If we want to get the required data from item with
specific column
<li>group_key:required when we insert/update data based on group.<br>
Ex:{<br>
 "parent_ref": "Ref",<br>
 "modal_helper": "Form helper name",<br>
 "title": "Add Group",<br>
 "button_label": "Save",<br>
 "button_id": "addgroup",<br>
 "item_key": "group_id",<br>
“group_key”:”group_id”<br>
 }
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
  <tr>
   <td>item_key
   </td>
   <td>id
   </td>
   <td>id
   </td>
   <td>Give column name if we want get the data from item except id.
   </td>
  </tr>
  <tr>
   <td>group_key
   </td>
   <td>In case of grouped data.If we do insert/update on  record.it will reflect
to that particular group based on group_key
   </td>
   <td>NA
   </td>
   <td>Column name<br>
ex:project_id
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
item_key:default id. Change if we want to get the data from different column
name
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
   <td>project(trigger_expression)
   </td>
  </tr>
  <tr>
   <td>item_key
   </td>
   <td>default id. Change if we want to get the data from different column name
   </td>
   <td>id
   </td>
   <td>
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
<li>id_required:false when we want to delete id from the data.in case of id is
not required.
<p>
    Otherwise form will go to update instead of inserting.
</p>
<ul>
<li>route_params:false When you want to append existing route params like
route_id,id,pid  then pass params value as true.
</li>
</ul>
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
{
</p>
<p>
"navigate_url":"url/routeKey1/routeKey2",
</p>
<p>
"routekey_obj":{"routeKey1":"CLOUD_ID","routeKey2":"ID"},
</p>
<p>
”Id_required”:false,
</p>
<p>
“route_params”:false
</p>
<p>
}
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
<li>Parent_ref:parent page ref
<li>{"slideout_url":"/slideoutthreeData","parent_ref":"list_data_ref","item_key":"id"}
</li>
</ul>
<h3>Appup_Show_slideout</h3>
<p>
It is  used to get the next row data in  slideout without closing the existing
slideout
</p>
<p>
For that you have to pass the parent page ref, url(when we click on a row we
will be getting a url  that url we have to give here ) .
{inc:0,parent_ref:`list_data_ref`,url:`https://qa.appup.com/runtime/#/slideoutthree/slideoutthreeData`}
</p>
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
<li>count_url: count_url given in parent helper.
<li>Save_filter:it's true if we want to apply the saved filter.<br>
Example:   <br>
{ "ref_obj":[{ "ref": "ref", <br>
        "url": "/siterecording-v2/session_recordings",
</li>
</ul>
<p>
                  "count_url":
"/siterecording-v2/session_recordings?fields=count(distinct
session_id)%20as%20count&order_by=created_date"<br>
             },{...}] ,<br>
          ”save_filter”:true<br>
        }
</p>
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
<li>Incase of using ac-dynamic-kanban helper need to pass stage_item_url from
the handler params.
<p>
    Eg:
</p>
<p>
    {
</p>
<p>
    "stage_item_url": {
</p>
<p>
     "stage_url":"stage url",
</p>
<p>
     "item_url":“item url"
</p>
<p>
    },
</p>
<p>
     "url": "url",
</p>
<p>
     "search_fields": ["status", "name"],
</p>
<p>
     "dynamic_ref": "dynamicviewRef"
</p>
<p>
     }
</p>
<p>
    *change only the values
</p>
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
<h3>Appup_deserialize<br>
</h3>
<ul>
<li>deserialize form data based on where clause condition.
</li>
</ul>
<p>
Inputs to handlers:-
</p>
<ul>
<li>The REST url is get from either form builder edit key or handler params.
<li>where clause condition will get from route(id) or appup global object
([component   ref].id) or    handler params.
</li>
</ul>
<p>
Handler processing:-
</p>
<ul>
<li>It will fetch  data based on REST url and where clause condition from
server.
<li>It will read data from json output and set to form field values.
</li>
</ul>
<h3>Appup_deserialize_from_URLparams</h3>
<ul>
<li>It will get the form values from URLParams if exists.
<li>Making URLParams as json object and set to form fields values.
</li>
</ul>
<h3>Appup_bulk_all</h3>
<p>
    -   We have bulkParams to assign a value to all records.
</p>
<p>
    -   We have bulk url which is used to trigger workflow.
</p>
<p>
    -   We have filter params which are act as condition for all the records
instead of id’s
</p>
<p>
    -   We have to update records with out using id’s
</p>
<p>
</p>
<h3>Appup_bulk_select</h3>
<p>
     -   It has a bulk url where it has to trigger the workflow.
</p>
<p>
     -   It has jsonarray ie., array of id’s where we have to get bulk id’s
which ever we have selected.
</p>
<p>
     -   The bulkParams is used to assign a value to that particular id’s which
are we selected.
</p>
<h3>Appup_All_my_handler</h3>
<ul>
<li>It is used to filter particular user records and all the records.
</li>
</ul>
<p>
Params:-
</p>
<ul>
<li>parent_ref: Reference of parent( i.e., collection table ref,collection card
ref etc..,).
<li>append_key:It is an object where we can pass where clause to append
collection table, card etc..,(For all append_key is not required)
</li>
</ul>
<p>
Json format:-
</p>
<p>
{“parent_ref”:”newkan_list_viewRef”,”append_key”: {“where”:
“status=%27open%27”}}
</p>
<h3>Appup_drag_and_drop</h3>
<ul>
<li>It is used for drag and drop of cards and list view in collection grouped
card helpers.
</li>
</ul>
<p>
params:
</p>
<ul>
<li>parent_ref: Reference of parent( i.e.,,collection card ref).
<li>table : page_cms_table
</li>
</ul>
<p>
Json format:
</p>
<p>
{"parent_ref":"list_grouped_cardsRef","table":"page_cms_table"}
</p>
<h3>Appup_advanced_filter</h3>
<ul>
<li>It is used for apply and save filters in advanced filter with a reference
object where multiple references can be passed in handler params.
<p>
    Params :
</p>
<ul>
<li>ref_obj with multiple helper_refs and in case of applying the filter for
kanban view need to pass the stage url and item url otherwise no need of sending
the stage url and item url.
<p>
        Eg:
</p>
<p>
        { "ref_obj": [{
</p>
<p>
        "ref": "helper reference",
</p>
</li>
</ul>
</li>
</ul>
<p>
                      "url": "helper url" ,
</p>
<p>
                      “count_url”:"helper count_url"
</p>
<p>
        },
</p>
<p>
        {
</p>
<p>
         "ref": "kanban helper reference",
</p>
<p>
         “stage_url":"stage url",
</p>
<p>
         "item_url":"item url"
</p>
<p>
        }],
</p>
<p>
        "filter_method": "apply" }
</p>
<ul>
<li>filter_method : This param needs to be sent in handler params in case of
save functionality. When we click on save we need to display a modal in which
the filter name needs to be entered. The form helper which needs to be displayed
in a modal on click of save button needs to be sent as modal_helper in handler
params.
<p>
        Eg: {"modal_helper":"saveFilterForm","title":"Save
Filter","button_label":"Save","button_id":"savefilter_id","filter_method":"save"}
</p>
</li>
</ul>
<p>
Appup_automation.
</p>
<ul>
<li>It is used for form helper preload event after Appup_form_set_fields
<li>Need to pass parent ref,app name ,workflow index as params.
<li>Workflow index means inside form at which index you need the designer.
<li>When a user  uses  form_inline instead of Appup_form_set_fields then form
object will convert into array of objects in form_inline_preload  and then give
respective array index.
</li>
</ul>
<p>
ex:
</p>
<table>
  <tr>
<td>{"parent_ref":"Simple_forms2_refs","app_name":"pushly","workflow_index":"0"}
   </td>
   <td>
   </td>
  </tr>
</table>
<p>
Appup_integration_submit
</p>
<ul>
<li>This handler is used while authenticating the specific integration
<li>In this handler there is no need to pass any params just simply call this
handler while authenticating the integration form.
</li>
</ul>
<p>
Integration_preload
</p>
<ul>
<li>This handler is uses to get integrations of particular app  in vertical bar
<li>This handle is used in vertical bar preload,item click and category click
events.
<li>Params need to be passed in preload events are app name and parent ref.
<p>
     Preload
ex:{"app_name":"crmio","parent_ref":"new_integration_vertical_barRef"}
</p>
<ul>
<li>Params need to be passed in item click events are app name,parent ref and
category.
</li>
</ul>
</li>
</ul>
<p>
             Item click event ex:
{"app_name":"crmio","parent_ref":"new_integration_vertical_barRef","item":"item"}
</p>
<ul>
<li>Params need to be passed in category events are app name,parent ref and
category.
</li>
</ul>
<p>
            Category click event ex:
{"app_name":"crmio","parent_ref":"new_integration_grouped_cardsRef","category":"category"}
</p>
<h3>Appup_email_template</h3>
<ul>
<li>It is used to save template html data to a global variable
<li>Empty params
</li>
</ul>
<h3>Appup_mail_send</h3>
<ul>
<li>It is used to send email
<li>Need to pass appname in params e.g.,{‘app_name’ = ‘usertracker’}
</li>
</ul>
<h3>Prepopulate_for_verticalbar</h3>
<ul>
<li>It will fetch the entities from server and by providing inputs as server url
for vertical bar component
<li>Once we get entities from server we will form a array of JSON objects and
pass to  vertical bar component through item prop by using helper reference.
<li>Inputs:<br>
{ "table_name":"500project", "parent_ref":"projectVerticalBarTemplate2Ref"}
</li>
</ul>
<h3>UploadCSV</h3>
<ul>
<li> It will  read csv file data,form an array of JSON objects and store them
into a database.
</li>
</ul>
<p>
Inputs:<br>
  ex:{
</p>
<p>
	"table_name": "page_cms_table",
</p>
<p>
	"routeKey": {
</p>
<p>
		"routeKey": "pid",
</p>
<p>
		"routeColumn": "pid"
</p>
<p>
	},
</p>
<p>
	"itemKey": {
</p>
<p>
		"itemKey": "task_group_id",
</p>
<p>
		"itemColumn": "task_group_id"
</p>
<p>
	}
</p>
<p>
}
</p>
<h3>Appup_vertical_refresh</h3>
<ul>
<li>It will fetch data on demand based on project click.
<li>It will fetch data on item click in vertical bar
<li>Inputs :
<p>
    ex:{
</p>
<p>
    	"ref_obj": [
</p>
<p>
    		{
</p>
<p>
    			"ref": "taskGroupedTableTemplate2Ref",
</p>
<p>
    	"url":"https://handlerstest.500apps.com/v2/task_view?where=pid=routeKey1"
</p>
<p>
    		}]
</p>
<p>
         "routeKeyObj": {
</p>
<p>
    		"routeKey1": "pid"
</p>
<p>
    	},
</p>
<p>
    	"parent_ref":"projectVerticalBarTemplate2Ref"
</p>
<p>
    }
</p>
<h3>
    get_file_obj_from_local</h3>
<ul>
<li>It will read uploaded file data form local storage,drive..etc.
<li>Inputs: pass the column names to map and store in database
</li>
</ul>
</li>
</ul>
<p>
                {
</p>
<p>
	"name":"name",
</p>
<p>
	"type":"type",
</p>
<p>
	"size":"size",
</p>
<p>
                      "s3url":"file_url",
</p>
<p>
                       "thumbnail":"thumbnail"
</p>
<p>
                }
</p>
<h3>
    File_upload_in_db</h3>
<ul>
<li>It will store file data and s3 url into database
<li>It will generate thumbnail url  for images by hitting backend
<li>Inputs:
</li>
</ul>
<p>
      { "table_name":"resource_gallary" }
</p>
<h3>     Refresh_verticalbar</h3>
<ul>
<li>It will update items in vertical bar it we do db operation like
update,insert,delete..etc
<li>Inputs:<br>
ex:{"parent_ref":"projectVerticalBarTemplate2Ref"}
</li>
</ul>
<p>
Wizard_prefilleddata
</p>
<ul>
<li>It  is used to get the data prefilled .
<li>Example:In wizard if we have created three forms.In first form you will be
entering the data and you will click next button you will get another form.when
you click back button the form details should get prefilled.For that purpose you
have to use this
<ul>
<li>In wizard component you have to call this handler in COMPLETED_STEP and
CLICKED_BACK .
<li>Inputs:
</li>
</ul>
</li>
</ul>
<p>
          {"helpers":"wizard2LHS_wizard_ref"}  (wizard ref you have to pass)
</p>
<p>
Wizard_custum
</p>
<ul>
<li> It is used to get data from forms and form in to single object(single table
insert)
<li>Example:In wizard if we have created three forms.Then all three forms data
will formed in to single object .
<li> You have to call this  handler in FINISHED_STEP
<li>Inputs:
</li>
</ul>
<p>
        {"helper_ref":"wizard2LHS_wizard_ref"}
</p>
<p>
Wizard_form_deserialise_data
</p>
<ul>
<li> It is used to get the prefilled data	. In form we have to call this handler
after form_inline_preload.
<li>Inputs:
</li>
</ul>
<p>
           Empty handler params(empty object)
</p>
<p>
Appup_inline_formedit_preload
</p>
<ul>
<li> It is used to get the data prefilled in inline-form-edit component .
<li>Inputs:
<p>
    {
</p>
<p>
    "current_ref":"slideouttypeLhs_data_inline_foem_edit_ref",
</p>
<p>
    "table_name":"page_cms_table"
</p>
<p>
    }
</p>
</li>
</ul>
<p>
Form_inline_preload
</p>
<ul>
<li>When we use form-inline in form-builder component .
<li>  Gets Form JSON from UI_JSON and sets to Form helper.
<li>Inputs:Empty params.
</li>
</ul>
<h3>calcute_date</h3>
<ul>
<li>It will generate dates dynamically by selecting last month,last
year,Today...etc
</li>
</ul>
<h3>Appup_duplicate</h3>
<ul>
<li>It will duplicate the single record.
<li>It will fetch record based on id from the database what record to be
duplicated.it  will insert(duplicate) database.
<li>Inputs:
</li>
</ul>
<p>
        ex: {"getUrl":"v2/messages","columnName":"title","deleteKeys":["id",
"domain_id", "created_by", "created_date", "is_opt_in", "is_active",
"no_of_days", "updated_date", "updated_by"] }
</p>
<p>
</p>
<p>
</p>