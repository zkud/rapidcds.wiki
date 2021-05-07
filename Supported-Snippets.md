# Common

## Entity

Triggering Words: "entity"

Template:
```
entity ${1} : cuid, managed {
  ${2} : ${3};
}
```

## View

Triggering Words: "view"

Template:
```
view ${1} as select from
  ${2} as {3} {
    ${4} as ${5}
  };
```

## Service

Triggering Words: "service"

Template:
```
service ${1} {
  ${2} as projection on ${3};
}
```

## Entity Projection

Triggering Words: "entity", "entity-projection"

Template:
```
${1} as projection on ${2};
```

## Action

Triggering Words: "action"

Template:
```
action ${1} (${2} : ${3});
```

## Function

Triggering Words: "function"

Template:
```
function ${1} (${2} : ${3}) returns ${4};
```

# Auth

# Service's Entity Auth Annotation

Triggering Words: "annotate", "annotate-entity"

Template:
```
annotate ${1}.${2} with @(restrict: [
  { grant: 'READ', to: '${3}' },
  { grant: '*', to: '${4}' }
]);
```

# UI

## Mock UI App

Triggering Words: "ui-app"

Template:
```
annotate ${1}.${2} with @(UI: [
  HeaderInfo : {
    TypeName : '{@${3}>${4}}',
    TypeNamePlural : '{@${3}>${5}}',
    Title : {
      Value : ${6}
    },
    Description : {
      Value : ${7}
    }
  },

  FieldGroup#${8} : {
    Data : [
      { Value : ${9} }
    ]
  },

  Facets : [{
    $Type : 'UI.CollectionFacet',
    Label : '{@${3}>${10}}',
    Facets : [
      $Type : 'UI.ReferenceFacet',
      Label : '{@${3}>${11}}',
      Target : '@UI.FieldGroup#${8}'
    ] 
  }],
]);
```

## Mock Entity Fields Annotation

Triggering Words: "ui-fields"

Template:
```
annotate ${1}.${2} with @title : '{@${3}>${4}}' {
  ${5}
  @title : '{@${3}>${6}}';
}
```
