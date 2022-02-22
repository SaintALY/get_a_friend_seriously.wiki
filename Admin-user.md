Run these commands to gain admin rights

`rails g migration AddAdminToUsers admin:boolean
rails db:migrate`

`rails c
pry> user = User.where(email: 'change@sample.org').first
pry> user.admin = true
pry> user.save`