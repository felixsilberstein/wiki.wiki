When creating a custom input component and we need data to flow between the hosting and the custom component, vuejs offers .sync modifier, [more details here](https://vuejs.org/v2/guide/components-custom-events.html#sync-Modifier).

Follow this template when implementing this pattern:

input_myCustomComponent.vue:
```javascript
<script>
props: {
  // Declare the state object for synchronization
  state: Object,
  // :: other props
},

data () {
  return {
    // Declare the input fields to watch, these usually relate to the state
    watchForm: ['field1', 'field2', 'field3'],
  },
  // :: other fields
},

watch: {
  // Emit the update event when the state property changes with new values
  formChanged: function (newValue, oldValue) {
    var stateObject = {}
    // :: # modify stateObject
    this.$emit('update:state', stateObject)
  },
  // :: Other watches
},

computed: {
  // Util to detect changes fo any of the input fields
  formChanged: function () {
    return this.serializeFormState()
  },
  // :: Other computed
},

methods: {
  // Util to detect changes fo any of the inout fields
  serializeFormState () {
    var v = {}
    for (var k in this.watchForm) {
      // This check normalizes: null, '', undefined, and other [falsy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) values to false
      v[this.watchForm[k]] = this[this.watchForm[k]] ? this[this.watchForm[k]] : false
    }
    return JSON.stringify(v)
  },
  // :: Other methods
}
</script>
```
Then use it in the host component like this:
```javascript
<template>
  <myCustomInputComponent v-bind:state.sync="myCustomInputComponentValues"/>
  ::
</template>
<script>
data () {
  return {
    myCustomInputComponentValues: {},
    ::
  }
}
</script>
```

Same pattern can be used with v-model, only simpler

input_myCustomComponent2.vue:
```javascript
<script>
props: {
  // Declare the state object for synchronization
  value: Object, // You could add more types if you expect so, such as: [Array, Object]
  // :: other props
},

data () {
  return {
    // Declare the input fields to watch, these usually relate to the state
    watchForm: ['selected_ads', 'selected_orders', 'selected_groupBy'],
  },
  // :: other fields
},

watch: {
  // Emit the update event when the state property changes with new values
  formChanged: function (newValue, oldValue) {
    var valueObject = {}
    // :: # modify stateObject
    this.$emit('update:value', valueObject)
  },
  // :: Other watches
},

computed: {
  // Util to detect changes fo any of the input fields
  formChanged: function () {
    return this.serializeFormState()
  },
  // :: Other computed
},

methods: {
  // Util to detect changes fo any of the inout fields
  serializeFormState () {
    var v = {}
    for (var k in this.watchForm) {
      // This check normalizes: null, '', undefined, and other falsy values to false
      v[this.watchForm[k]] = this[this.watchForm[k]] ? this[this.watchForm[k]] : false
    }
    return JSON.stringify(v)
  },
  // :: Other methods
}
</script>
```
Then use it in the host component like this:
```javascript
<template>
  <myCustomInputComponent v-model.sync="myCustomInputComponentValues"/>
  ::
</template>
<script>
data () {
  return {
    myCustomInputComponentValues: {},
    ::
  }
}
</script>
```