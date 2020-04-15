# ActiveRecord
## Quickly copy a prod object
On prod dashboard-console:
```
json = User.find_by(name: 'dayne').to_json
```
On local dashboard-console:
```
json = <copy/pasted value>
User.new(ActiveSupport::JSON.decode(json))
```