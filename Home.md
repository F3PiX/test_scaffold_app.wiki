Welcome to the test_scaffold_app wiki!

Undo the generated files: 
$ rails destroy scaffold MyApp  (don't forget to rollback migrations if you did db:migrate

$ rails g scaffold Thing #=> an empty model and a full controller 
$ rails g scaffold Thing attr1:type attr2:type #=> add attributes to the model.
  NOTE: title:string:unique doesn't work (Do you need to set it as an index too?)
