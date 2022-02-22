Run these commands to gain admin rights

`rails g migration AddAdminToUsers admin:boolean
rails db:migrate`

`rails c
pry> user = User.where(email: 'change@sample.org').first
pry> user.admin = true
pry> user.save`

# DB Schema for Get A Friend Seriously
![DB_schema_Get_A_Friend_Seriously](https://user-images.githubusercontent.com/92914760/155093328-00e56e1d-6b9c-4eee-8273-d5f1b0755cc3.png)

