The `AddForm` is a modal that abstracts away form elements to simple objects.

To utilize the `AddForm`, create an array of objects with a `type` field. 

`type` may be one of:
* `FORM_TYPE.TEXT`
* `FORM_TYPE.PICKER`
* `FORM_TYPE.SWITCH`

Along with `TEXT`, include a `multiline` field.  
Along with `PICKER`, include a `items` field, which is an array of strings that will be able to be selected.  
In addition, both support a `label` field, which will display above the form element.

Pass this array as a `forms` prop to the `AddForm` component. You must also include the following:
* `visible`, a boolean that will determine whether or not the modal is visible
* `onSubmit`, a callback function that will receive the form values as an array
* `onClose`, since the modal cannot close itself, pass it a callback which will set its visibility to `false`

##Example

      <AddForm
        forms={[
          {type: FORM_TYPE.TEXT, label: 'Name', multiline: true},
          {type: FORM_TYPE.PICKER, label: 'Alliance', items: ['Jedi', 'Sith']},
          {type: FORM_TYPE.SWITCH, label: "Last Of"}
        ]}
        visible={this.state.addFormVisible}
        onSubmit={vals => this.doPOST(...vals)}
        onClose={() => this.setState({addFormVisible: false})}
      />

![l33t selector modal](http://i.imgur.com/cnVqHML.png)