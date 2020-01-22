# Ruby test stuff
## Test setup
* `setup do`
* `teardown do`

# UI Tests
## Single UI Test File
`pushd dashboard/test/ui; bundle exec ./runner.rb -l -f features/sometest.feature; popd`

Something to try soon would be the following:
`bundle exec rake test:ui feature=dashboard/test/ui/features/sometest.feature`

# Auto run tests on file change

## UI Test
`find . -type f \( -name "*.rb" -o -name "*.feature" \) | entr -scr 'pushd dashboard/test/ui; ./runner.rb -l --html --eyes -f features/markdown_rendering.feature; popd'`

## Dashboard test
`find . -type f \( -name "*.rb" -o -name "*.feature" \) | entr -scr 'pushd dashboard; RAILS_ENV=test bundle exec spring testunit test/controllers/courses_controller_test.rb --name test_user_calling_get_index_should_receive_success; popd'`

# Errors
TODO get actual error
```
needs migrate 
```
Do this:
```
pushd dashboard; bundle exec rake db:migrate RAILS_ENV=test; popd
```