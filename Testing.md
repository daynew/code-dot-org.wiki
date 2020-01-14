# UI Tests
## Single UI Test File
`pushd dashboard/test/ui; bundle exec ./runner.rb -l -f features/sometest.feature; popd`

Something to try soon would be the following:
`bundle exec rake test:ui feature=dashboard/test/ui/features/sometest.feature`