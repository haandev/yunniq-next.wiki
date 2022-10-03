This project aims to provide a no-code capable db, the dashboard that will manage it, and the rest-graphql api output to be provided to the clients.

Since all possibilities will be created on-the-fly, it is aimed to gain new capabilities through the UI, along with zero-down-time during production.

goals:
*The query criteria on the model should be extensible (
not just id for example  
/langcode/modelname/:id/  
/langcode/modelname/:id/:ownCriteria1/ownCriteria2  
/langcode/modelname/:id/:ownCriteria1/customCriteria  

When associating other models on the layout designer, [own field, custom field] )
*When associating the model, according to what the sub-model will come:
  - the accesor word specified in the registered relations,
  - query [according to the data in the primary model, according to the custom field, according to both, if there is a registered relationship, it can even be according to all three together with the accessor word]
* restful active option should be asked on the model
 -- /langcode/modelname/:id/builder returns what is required for the ui
 -- standard rest endpoints (crud)
 -- custom ones (read-only)
 -- The query criteria of the custom ones are fixed (equal to the model query criteria)
 -- group and role based authorization, no guest added route
- a sorting criterion can be added according to the criteria
**** Is the data from the associated model a list? multiple or single

*While updating a record of the model on the dashboard, I should be able to edit the 1-1 related ones.

* Strong multi-language support
  -- when adding any field, selecting isLocalized will automatically generate a model named {Model Name}Locale.

* Dynamically presenting powerful seo features
 --a model that should actually be added manually (eg Seo) should be added with a 1:1 relation.
*Image upload, creating variants during upload, cleaning abandoned files
*strong statistical records for records and pages
*More field options for creating dashboard-ui
*group and role based authorization
*layout designer for storefront-ui (views should also be created, boolean value to see if layout settings are active on a model)