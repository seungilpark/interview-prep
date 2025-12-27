# Ruby on Rails 2025 Complete Guide

## Table of Contents
1. [Rails Fundamentals](#fundamentals)
2. [Rails 8 Latest Features](#rails-8-features)
3. [ActiveRecord & Database](#activerecord)
4. [Controllers & Routing](#controllers-routing)
5. [Views & Templates (ERB vs Haml)](#views)
6. [Authentication & Authorization](#auth)
7. [Testing Rails Applications](#testing)
8. [Security Best Practices](#security)
9. [Performance Optimization](#performance)
10. [Interview Questions](#interview-questions)

---

## Rails Fundamentals {#fundamentals}

### MVC Architecture

**Model** - Represents data and business logic:
```ruby
class User < ApplicationRecord
  has_many :posts
  validates :email, presence: true, uniqueness: true
  
  def admin?
    role == 'admin'
  end
end
```

**View** - Renders templates (ERB/Haml):
```erb
<!-- app/views/users/show.html.erb -->
<h1><%= @user.name %></h1>
<p><%= @user.email %></p>
<%= link_to 'Posts', user_posts_path(@user) %>
```

**Controller** - Handles requests and orchestrates logic:
```ruby
class UsersController < ApplicationController
  before_action :authenticate_user!, except: [:show]
  
  def show
    @user = User.find(params[:id])
    authorize_user!(@user)
  end
  
  def create
    @user = User.new(user_params)
    if @user.save
      redirect_to @user, notice: 'User created'
    else
      render :new
    end
  end
  
  private
  
  def user_params
    params.require(:user).permit(:name, :email, :password)
  end
end
```

### Rails Project Structure

```
my_app/
├── app/
│   ├── models/
│   ├── controllers/
│   ├── views/
│   ├── helpers/
│   ├── jobs/
│   ├── mailers/
│   └── channels/
├── config/
│   ├── routes.rb
│   ├── database.yml
│   ├── credentials.yml.enc
│   └── environments/
├── db/
│   ├── migrate/
│   ├── schema.rb
│   └── seeds.rb
├── spec/ (or test/)
├── Gemfile
├── Gemfile.lock
└── public/
```

---

## Rails 8 Latest Features {#rails-8-features}

### Solid Suite (Production Defaults)

Rails 8 introduces "Solid" as default for production:

**Solid Queue** - Database-backed job processor (replaces Sidekiq):
```ruby
# Gemfile
gem 'solid_queue'

# config/environments/production.rb
config.active_job.queue_adapter = :solid_queue

# Usage
class SendEmailJob < ApplicationJob
  queue_as :mailers
  
  def perform(user_id)
    user = User.find(user_id)
    UserMailer.welcome(user).deliver_later
  end
end

# Enqueue job
SendEmailJob.set(wait: 1.hour).perform_later(user.id)
```

**Solid Cache** - In-memory cache without Redis:
```ruby
# config/environments/production.rb
config.cache_store = :solid_cache_store

# Usage
Rails.cache.write('user:1', user_data, expires_in: 1.hour)
Rails.cache.read('user:1')
Rails.cache.delete('user:1')
```

**Kamal** - Container deployment with zero-downtime releases:
```bash
# Deploy with Kamal
kamal setup
kamal deploy
kamal redeploy
```

### Enhanced Credentials Management

```ruby
# Edit production credentials
bin/rails credentials:edit --environment production

# Edit staging credentials
bin/rails credentials:edit --environment staging

# Access in code
Rails.application.credentials.dig(:smtp, :address)
Rails.application.credentials.aws.access_key_id
```

### Automatic Template Escaping

```erb
<!-- Rails 8: Automatically escaped by default -->
<%= user_generated_content %>

<!-- Explicitly mark as safe only when certain -->
<%= sanitize(user_content, tags: %w[p br strong em]) %>
```

### Virtual Columns in Models

```ruby
class User < ApplicationRecord
  attribute :full_name, :string
  
  before_save :set_full_name
  
  private
  
  def set_full_name
    self.full_name = "#{first_name} #{last_name}"
  end
end
```

### Faster ActiveRecord Queries

```ruby
# Rails 8: select_count for faster count queries
User.where(active: true).select_count
# vs
User.where(active: true).count

# Batch processing with better performance
User.in_batches(of: 1000).update_all(status: 'active')
```

---

## ActiveRecord & Database {#activerecord}

### Model Associations

```ruby
# One-to-Many
class Author < ApplicationRecord
  has_many :books
  has_many :readers, through: :books
end

class Book < ApplicationRecord
  belongs_to :author
  has_many :reviews
end

# Many-to-Many
class User < ApplicationRecord
  has_many :user_roles
  has_many :roles, through: :user_roles
end

class Role < ApplicationRecord
  has_many :user_roles
  has_many :users, through: :user_roles
end

# Using associations
author.books.create(title: 'New Book')
book.author.update(name: 'New Name')
author.books.where(published: true)
```

### Validations

```ruby
class User < ApplicationRecord
  validates :email, presence: true, uniqueness: true, format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :password, presence: true, length: { minimum: 8 }
  validates :role, inclusion: { in: %w[admin user guest] }
  validates :age, numericality: { greater_than: 0, less_than: 150 }
  
  validate :custom_validation
  
  private
  
  def custom_validation
    if email.downcase == 'admin@example.com'
      errors.add(:email, 'is reserved')
    end
  end
end
```

### Scopes

```ruby
class Post < ApplicationRecord
  scope :published, -> { where(published: true) }
  scope :recent, -> { order(created_at: :desc) }
  scope :by_author, ->(author_id) { where(author_id: author_id) }
  
  # Chaining
  Post.published.recent.by_author(1)
end
```

### Callbacks

```ruby
class User < ApplicationRecord
  before_save :normalize_email
  after_create :send_welcome_email
  before_destroy :archive_data
  
  private
  
  def normalize_email
    self.email = email.downcase.strip
  end
  
  def send_welcome_email
    UserMailer.welcome(self).deliver_later
  end
end
```

---

## Controllers & Routing {#controllers-routing}

### RESTful Routing

```ruby
# config/routes.rb
Rails.application.routes.draw do
  resources :posts do
    resources :comments
    member do
      post :publish
      delete :unpublish
    end
    collection do
      get :drafts
      get :published
    end
  end
  
  # Generates 7 REST routes for posts
  # GET    /posts              => posts#index
  # GET    /posts/new          => posts#new
  # POST   /posts              => posts#create
  # GET    /posts/:id          => posts#show
  # GET    /posts/:id/edit     => posts#edit
  # PATCH  /posts/:id          => posts#update
  # DELETE /posts/:id          => posts#destroy
end
```

### Strong Parameters

```ruby
class PostsController < ApplicationController
  def create
    @post = Post.new(post_params)
    @post.save
  end
  
  private
  
  def post_params
    params.require(:post).permit(:title, :content, :published, tags: [])
  end
end
```

### Filters & Actions

```ruby
class AdminController < ApplicationController
  before_action :authenticate_user!
  before_action :authorize_admin!
  skip_before_action :authorize_admin!, only: [:dashboard]
  
  def dashboard
    @stats = Stats.all
  end
  
  private
  
  def authorize_admin!
    redirect_to root_path unless current_user.admin?
  end
end
```

---

## Views & Templates {#views}

### ERB (Embedded Ruby)

```erb
<!-- Standard HTML with Ruby -->
<div class="user-card">
  <h2><%= @user.name %></h2>
  
  <!-- Conditional rendering -->
  <% if @user.premium? %>
    <span class="badge">Premium</span>
  <% end %>
  
  <!-- Loops -->
  <ul>
    <% @user.posts.each do |post| %>
      <li><%= link_to post.title, post_path(post) %></li>
    <% end %>
  </ul>
  
  <!-- Comments are invisible in output -->
  <%# This comment won't show in HTML %>
  
  <!-- Safe output of unescaped HTML -->
  <%= sanitize(@user.bio, tags: %w[p strong em]) %>
  
  <!-- Helpers -->
  <%= number_to_currency(@user.balance) %>
  <%= time_ago_in_words(@user.created_at) %>
</div>
```

### Haml (Alternative Template Language)

```haml
/ Haml - more concise, indentation-based
.user-card
  %h2= @user.name
  
  - if @user.premium?
    %span.badge Premium
  
  %ul
    - @user.posts.each do |post|
      %li= link_to post.title, post_path(post)
  
  / Comment won't show
  = sanitize(@user.bio, tags: %w[p strong em])
  
  = number_to_currency(@user.balance)
  = time_ago_in_words(@user.created_at)
```

### Partials & Layouts

```erb
<!-- app/views/layouts/application.html.erb -->
<!DOCTYPE html>
<html>
  <head>
    <title>My App</title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    <%= stylesheet_link_tag "application", "data-turbo-track": "reload" %>
  </head>
  
  <body>
    <%= render 'shared/navbar' %>
    
    <main class="container">
      <%= yield %>
    </main>
    
    <%= render 'shared/footer' %>
  </body>
</html>

<!-- app/views/posts/_post.html.erb (Partial) -->
<article class="post">
  <h3><%= link_to post.title, post %></h3>
  <p><%= post.excerpt %></p>
  <%= link_to 'Read More', post %>
</article>

<!-- Usage in posts/index.html.erb -->
<%= render @posts %>
<!-- or -->
<%= render 'post', collection: @posts, as: :post %>
```

---

## Authentication & Authorization {#auth}

### Devise Gem Setup

```ruby
# Gemfile
gem 'devise'

# Generate user model
rails generate devise:install
rails generate devise User

# Add to routes
devise_for :users

# Use in controllers
class PostsController < ApplicationController
  before_action :authenticate_user!
  
  def create
    @post = current_user.posts.create(post_params)
  end
end
```

### Custom Authentication with bcrypt

```ruby
# Gemfile
gem 'bcrypt'

# User model
class User < ApplicationRecord
  has_secure_password
  validates :email, presence: true, uniqueness: true
  validates :password, length: { minimum: 8 }, allow_nil: true
end

# Sessions controller
class SessionsController < ApplicationController
  def create
    @user = User.find_by(email: params[:email])
    
    if @user&.authenticate(params[:password])
      session[:user_id] = @user.id
      redirect_to @user
    else
      render :new, alert: 'Invalid credentials'
    end
  end
end
```

### Authorization with Pundit

```ruby
# Gemfile
gem 'pundit'

# app/policies/post_policy.rb
class PostPolicy < ApplicationPolicy
  def create?
    user.present?
  end
  
  def update?
    user == record.author
  end
  
  def destroy?
    user.admin? || user == record.author
  end
end

# In controller
class PostsController < ApplicationController
  include Pundit::Authorization
  
  def edit
    @post = Post.find(params[:id])
    authorize @post
  end
  
  def update
    @post = Post.find(params[:id])
    authorize @post
    @post.update(post_params)
  end
end

# In views
<% if policy(@post).update? %>
  <%= link_to 'Edit', edit_post_path(@post) %>
<% end %>
```

---

## Testing Rails Applications {#testing}

### RSpec Setup

```ruby
# Gemfile (test group)
gem 'rspec-rails'
gem 'factory_bot_rails'
gem 'shoulda-matchers'

rails generate rspec:install
```

### Model Testing

```ruby
# spec/models/user_spec.rb
RSpec.describe User, type: :model do
  describe 'validations' do
    it { is_expected.to validate_presence_of(:email) }
    it { is_expected.to validate_uniqueness_of(:email) }
    it { is_expected.to have_many(:posts) }
  end
  
  describe '#admin?' do
    let(:admin) { create(:user, role: 'admin') }
    let(:user) { create(:user, role: 'user') }
    
    it 'returns true for admin' do
      expect(admin.admin?).to be true
    end
    
    it 'returns false for regular user' do
      expect(user.admin?).to be false
    end
  end
end
```

### Controller Testing

```ruby
# spec/controllers/posts_controller_spec.rb
RSpec.describe PostsController, type: :controller do
  let(:user) { create(:user) }
  let(:post) { create(:post, author: user) }
  
  describe 'GET #show' do
    it 'assigns @post' do
      get :show, params: { id: post }
      expect(assigns(:post)).to eq(post)
    end
    
    it 'renders show template' do
      get :show, params: { id: post }
      expect(response).to render_template(:show)
    end
  end
  
  describe 'POST #create' do
    context 'with valid params' do
      it 'creates a new post' do
        sign_in user
        expect {
          post :create, params: { post: attributes_for(:post) }
        }.to change(Post, :count).by(1)
      end
    end
    
    context 'with invalid params' do
      it 'does not save the post' do
        sign_in user
        expect {
          post :create, params: { post: { title: '' } }
        }.not_to change(Post, :count)
      end
    end
  end
end
```

---

## Security Best Practices {#security}

### Protection Against Common Vulnerabilities

**1. SQL Injection Prevention:**
```ruby
# Bad
User.where("email = '#{params[:email]}'")

# Good - Use parameterized queries
User.where(email: params[:email])
User.where('email = ?', params[:email])
```

**2. Cross-Site Scripting (XSS) Prevention:**
```erb
<!-- Bad - outputs unescaped HTML -->
<%= @user.bio %>

<!-- Good - automatically escapes -->
<%= h @user.bio %>

<!-- Good - sanitize specific tags -->
<%= sanitize(@user.bio, tags: %w[p br strong em]) %>
```

**3. Cross-Site Request Forgery (CSRF) Protection:**
```erb
<!-- Rails automatically includes CSRF token in forms -->
<%= form_with model: @post do |f| %>
  <%= f.text_field :title %>
  <%= f.submit %>
<% end %>
```

**4. Mass Assignment Protection:**
```ruby
# Use strong parameters
def post_params
  params.require(:post).permit(:title, :content, :published)
  # Explicitly whitelist attributes
end
```

**5. Password Security:**
```ruby
class User < ApplicationRecord
  has_secure_password # Uses bcrypt by default
  validates :password, length: { minimum: 8 }
  
  # Never store passwords in plain text
  # has_secure_password handles hashing automatically
end
```

---

## Performance Optimization {#performance}

### N+1 Query Prevention

```ruby
# Bad - N+1 queries
@posts = Post.all
@posts.each do |post|
  puts post.author.name # Query for each post!
end

# Good - Eager loading
@posts = Post.includes(:author)
@posts.each do |post|
  puts post.author.name # No extra queries
end

# Multiple associations
@posts = Post.includes(:author, :comments, :tags)

# Nested includes
@posts = Post.includes(author: :profile, comments: :author)
```

### Caching Strategies

```ruby
# Fragment caching
<% cache @post do %>
  <h1><%= @post.title %></h1>
  <p><%= @post.content %></p>
<% end %>

# Expiring cache
@post.touch(:updated_at) # Cache expires automatically

# Query result caching
class Post < ApplicationRecord
  def expensive_calculation
    Rails.cache.fetch("post:#{id}:calculation", expires_in: 1.hour) do
      # Expensive operation
      expensive_algorithm
    end
  end
end
```

### Background Jobs

```ruby
class SendBulkEmailJob < ApplicationJob
  queue_as :mailers
  
  def perform(user_ids)
    User.where(id: user_ids).find_each do |user|
      UserMailer.newsletter(user).deliver_later
    end
  end
end

# Enqueue
SendBulkEmailJob.set(wait: 1.hour).perform_later(user_ids)
```

---

## Interview Questions {#interview-questions}

**Q: What are Rails migrations and why are they important?**

A: Migrations are version-controlled database schema changes:
```ruby
class CreateUsers < ActiveRecord::Migration[7.0]
  def change
    create_table :users do |t|
      t.string :email, null: false
      t.string :password_digest
      t.timestamps
    end
    add_index :users, :email, unique: true
  end
end

rails db:migrate  # Run migrations
rails db:rollback # Revert last migration
```

**Q: Explain Active Record associations and when to use each.**

A: Associations define relationships between models using methods and database foreign keys.

**Q: What is the difference between `save` and `save!`?**

A: `save` returns false on failure, `save!` raises an exception.

**Q: How does Rails prevent SQL injection?**

A: Rails uses parameterized queries. Always use `where(column: value)` instead of string interpolation.

---

## Best Practices Checklist

- [ ] Use Rails conventions (CoC)
- [ ] Validate input with model validations
- [ ] Use strong parameters in controllers
- [ ] Implement proper authentication & authorization
- [ ] Eager load associations to prevent N+1 queries
- [ ] Cache expensive operations
- [ ] Use background jobs for long-running tasks
- [ ] Write comprehensive tests
- [ ] Keep controllers thin, models fat
- [ ] Use scopes for query encapsulation
- [ ] Protect against CSRF, XSS, SQL injection
- [ ] Use encrypted credentials for secrets