* $ruby new todo --skip-test-unit /*mini test can run side by side with the test unit*/
we can install mini-test by :
* Add it to the gem file.
* Run installed generator.
/*to install in gemfile*/
* We need to create group for text and development environment
* new group: development, :test do
* gem “minitest-rails”
* rails g mini-test: install /*going to create help profile in test directory */
* rails g scaffold task name: string completed date: date time /*creating a new
scaffold for task*/
(difference between test and mini-test is files are not located under unit of function
but located in testing )
Before test we need to run migration and prepare database.
* rake db: migration
* rake db: test: prepare
* rake mini-test: models
task_test (testing of work)
* require “minitest_helper”
* describe task do
* it “require a name to bre valid” do
* task= task.new
* refute task.valid?
* assert task.errors[:name]
