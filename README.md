# Ruby on Rails Cheat Sheet

A comprehensive reference for Ruby on Rails - a server-side web application framework written in Ruby under the MIT License.

---

## Table of Contents
- [Installation and Setup](#installation-and-setup)
- [MVC Architecture](#mvc-architecture)
- [Routing](#routing)
- [Controllers](#controllers)
- [Models and ActiveRecord](#models-and-activerecord)
- [Views and ERB](#views-and-erb)
- [Database Migrations](#database-migrations)
- [Forms and Validations](#forms-and-validations)
- [Authentication](#authentication)
- [Testing](#testing)
- [Rails Commands](#rails-commands)

---

## Installation and Setup

### Installation
```bash
# Install Ruby and Rails
gem install rails

# Create new Rails app
rails new my_app
cd my_app

# With specific database
rails new my_app --database=postgresql

# Start server
rails server
# or
rails s
```

### Gemfile
```ruby
# Gemfile
source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby '3.0.0'

gem 'rails', '~> 7.0.0'
gem 'pg', '~> 1.1'
gem 'puma', '~> 5.0'
gem 'sass-rails', '>= 6'
gem 'webpacker', '~> 5.0'
gem 'turbo-rails'
gem 'stimulus-rails'
gem 'jbuilder', '~> 2.7'
gem 'bootsnap', '>= 1.4.4', require: false
gem 'devise' # Authentication
gem 'image_processing', '~> 1.2' # Images

group :development, :test do
  gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
  gem 'rspec-rails'
  gem 'factory_bot_rails'
end

group :development do
  gem 'web-console', '>= 4.1.0'
  gem 'listen', '~> 3.3'
  gem 'spring'
end
```

## MVC Architecture

### Model-View-Controller Pattern
```ruby
# Model (app/models/post.rb)
class Post < ApplicationRecord
  belongs_to :user
  has_many :comments, dependent: :destroy
  
  validates :title, presence: true, length: { maximum: 100 }
  validates :content, presence: true
  
  scope :published, -> { where(published: true) }
  scope :recent, -> { order(created_at: :desc) }
end

# View (app/views/posts/index.html.erb)
<% @posts.each do |post| %>
  <div class="post">
    <h2><%= link_to post.title, post_path(post) %></h2>
    <p><%= truncate(post.content, length: 200) %></p>
    <small>by <%= post.user.name %> on <%= post.created_at.strftime('%B %d, %Y') %></small>
  </div>
<% end %>

# Controller (app/controllers/posts_controller.rb)
class PostsController < ApplicationController
  before_action :authenticate_user!, except: [:index, :show]
  before_action :set_post, only: [:show, :edit, :update, :destroy]
  
  def index
    @posts = Post.published.recent.includes(:user)
  end
  
  def show
  end
  
  def new
    @post = current_user.posts.build
  end
  
  def create
    @post = current_user.posts.build(post_params)
    if @post.save
      redirect_to @post, notice: 'Post created successfully!'
    else
      render :new
    end
  end
  
  private
  
  def set_post
    @post = Post.find(params[:id])
  end
  
  def post_params
    params.require(:post).permit(:title, :content, :published)
  end
end
```

## Routing

### Routes Configuration
```ruby
# config/routes.rb
Rails.application.routes.draw do
  root 'posts#index'
  
  # RESTful routes
  resources :posts do
    resources :comments, except: [:show, :index]
  end
  
  resources :users, only: [:show, :edit, :update]
  
  # Custom routes
  get '/about', to: 'pages#about'
  get '/search', to: 'posts#search'
  
  # Named routes
  get '/dashboard', to: 'users#dashboard', as: 'user_dashboard'
  
  # Nested routes
  resources :categories do
    resources :posts, except: [:index]
  end
  
  # Namespace
  namespace :admin do
    resources :posts
    resources :users
  end
  
  # API routes
  namespace :api do
    namespace :v1 do
      resources :posts, only: [:index, :show]
    end
  end
  
  # Constraints
  get '/posts/:id', to: 'posts#show', constraints: { id: /\d+/ }
  
  # Route helpers
  # post_path(post) -> /posts/1
  # posts_path -> /posts
  # new_post_path -> /posts/new
  # edit_post_path(post) -> /posts/1/edit
end
```

## Controllers

### Controller Basics
```ruby
class PostsController < ApplicationController
  before_action :authenticate_user!, except: [:index, :show]
  before_action :set_post, only: [:show, :edit, :update, :destroy]
  before_action :check_owner, only: [:edit, :update, :destroy]
  
  # GET /posts
  def index
    @posts = Post.includes(:user, :comments).page(params[:page])
    @posts = @posts.where('title ILIKE ?', "%#{params[:search]}%") if params[:search].present?
    
    respond_to do |format|
      format.html
      format.json { render json: @posts }
      format.xml { render xml: @posts }
    end
  end
  
  # GET /posts/1
  def show
    @comment = Comment.new
    @comments = @post.comments.includes(:user).order(:created_at)
  end
  
  # GET /posts/new
  def new
    @post = current_user.posts.build
  end
  
  # POST /posts
  def create
    @post = current_user.posts.build(post_params)
    
    if @post.save
      PostMailer.published_notification(@post).deliver_later if @post.published?
      redirect_to @post, notice: 'Post created successfully!'
    else
      render :new, status: :unprocessable_entity
    end
  end
  
  # PATCH/PUT /posts/1
  def update
    if @post.update(post_params)
      redirect_to @post, notice: 'Post updated successfully!'
    else
      render :edit, status: :unprocessable_entity
    end
  end
  
  # DELETE /posts/1
  def destroy
    @post.destroy
    redirect_to posts_path, notice: 'Post deleted successfully!'
  end
  
  private
  
  def set_post
    @post = Post.find(params[:id])
  end
  
  def check_owner
    redirect_to posts_path unless @post.user == current_user || current_user.admin?
  end
  
  def post_params
    params.require(:post).permit(:title, :content, :published, :category_id, tag_ids: [])
  end
end

# API Controller
class Api::V1::PostsController < ApplicationController
  protect_from_forgery with: :null_session
  before_action :authenticate_api_user!
  
  def index
    @posts = Post.published.includes(:user)
    render json: @posts.as_json(include: :user)
  end
  
  def show
    @post = Post.find(params[:id])
    render json: @post.as_json(include: [:user, :comments])
  end
end
```

## Models and ActiveRecord

### ActiveRecord Models
```ruby
class User < ApplicationRecord
  has_secure_password
  
  has_many :posts, dependent: :destroy
  has_many :comments, dependent: :destroy
  has_one_attached :avatar
  
  validates :email, presence: true, uniqueness: true, format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :name, presence: true, length: { minimum: 2, maximum: 50 }
  
  before_save :downcase_email
  
  scope :active, -> { where(active: true) }
  scope :admins, -> { where(admin: true) }
  
  def full_name
    "#{first_name} #{last_name}"
  end
  
  def admin?
    admin
  end
  
  private
  
  def downcase_email
    email.downcase!
  end
end

class Post < ApplicationRecord
  belongs_to :user
  belongs_to :category, optional: true
  has_many :comments, dependent: :destroy
  has_and_belongs_to_many :tags
  has_one_attached :featured_image
  
  validates :title, presence: true, length: { maximum: 100 }
  validates :content, presence: true, length: { minimum: 10 }
  
  scope :published, -> { where(published: true) }
  scope :recent, -> { order(created_at: :desc) }
  scope :by_category, ->(category) { where(category: category) }
  
  before_save :generate_slug
  after_create :send_notification
  
  def excerpt(limit = 150)
    content.truncate(limit)
  end
  
  def published?
    published
  end
  
  private
  
  def generate_slug
    self.slug = title.parameterize
  end
  
  def send_notification
    PostNotificationJob.perform_later(self)
  end
end

# Associations
class Category < ApplicationRecord
  has_many :posts
  validates :name, presence: true, uniqueness: true
end

class Tag < ApplicationRecord
  has_and_belongs_to_many :posts
  validates :name, presence: true, uniqueness: true
end

class Comment < ApplicationRecord
  belongs_to :post
  belongs_to :user
  
  validates :content, presence: true, length: { minimum: 5 }
end
```

### ActiveRecord Queries
```ruby
# Basic queries
User.all
User.find(1)
User.find_by(email: 'user@example.com')
User.where(active: true)
User.where('created_at > ?', 1.week.ago)

# Chaining queries
User.where(active: true).order(:name).limit(10)
Post.published.recent.includes(:user, :comments)

# Joins
Post.joins(:user).where(users: { active: true })
User.joins(:posts).group('users.id').having('count(posts.id) > 5')

# Includes (eager loading)
Post.includes(:user, :comments, :tags)

# Aggregations
Post.count
Post.average(:view_count)
User.joins(:posts).group('users.id').count('posts.id')

# Scopes with arguments
scope :by_status, ->(status) { where(status: status) }
scope :created_between, ->(start_date, end_date) { where(created_at: start_date..end_date) }

# Complex queries
Post.where(user: User.admins)
    .or(Post.where(featured: true))
    .includes(:user)
    .order(:created_at)

# Raw SQL
Post.find_by_sql("SELECT * FROM posts WHERE title ILIKE '%rails%'")
User.connection.execute("SELECT COUNT(*) FROM users")
```

## Views and ERB

### ERB Templates
```erb
<!-- app/views/layouts/application.html.erb -->
<!DOCTYPE html>
<html>
  <head>
    <title><%= content_for?(:title) ? yield(:title) : "My Rails App" %></title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    
    <%= stylesheet_link_tag 'application', 'data-turbo-track': 'reload' %>
    <%= javascript_importmap_tags %>
  </head>

  <body>
    <nav class="navbar">
      <%= link_to "Home", root_path, class: "nav-link" %>
      <%= link_to "Posts", posts_path, class: "nav-link" %>
      
      <% if user_signed_in? %>
        <%= link_to "Dashboard", user_dashboard_path, class: "nav-link" %>
        <%= link_to "Logout", destroy_user_session_path, method: :delete, class: "nav-link" %>
      <% else %>
        <%= link_to "Login", new_user_session_path, class: "nav-link" %>
        <%= link_to "Sign Up", new_user_registration_path, class: "nav-link" %>
      <% end %>
    </nav>
    
    <main>
      <% flash.each do |type, message| %>
        <div class="alert alert-<%= type %>">
          <%= message %>
        </div>
      <% end %>
      
      <%= yield %>
    </main>
  </body>
</html>

<!-- app/views/posts/index.html.erb -->
<% content_for :title, "All Posts" %>

<div class="posts-index">
  <h1>All Posts</h1>
  
  <%= link_to "New Post", new_post_path, class: "btn btn-primary" if can? :create, Post %>
  
  <% @posts.each do |post| %>
    <article class="post-card">
      <h2><%= link_to post.title, post_path(post) %></h2>
      <p><%= simple_format(post.excerpt) %></p>
      
      <div class="post-meta">
        <small>
          by <%= link_to post.user.name, user_path(post.user) %>
          on <%= post.created_at.strftime("%B %d, %Y") %>
        </small>
        
        <% if post.tags.any? %>
          <div class="tags">
            <% post.tags.each do |tag| %>
              <span class="tag"><%= tag.name %></span>
            <% end %>
          </div>
        <% end %>
      </div>
      
      <% if can? :edit, post %>
        <div class="actions">
          <%= link_to "Edit", edit_post_path(post), class: "btn btn-sm" %>
          <%= link_to "Delete", post_path(post), method: :delete, 
                      confirm: "Are you sure?", class: "btn btn-danger btn-sm" %>
        </div>
      <% end %>
    </article>
  <% end %>
  
  <%= paginate @posts if respond_to?(:paginate) %>
</div>

<!-- Partials -->
<!-- app/views/posts/_post.html.erb -->
<div class="post" id="post_<%= post.id %>">
  <h3><%= link_to post.title, post_path(post) %></h3>
  <p><%= truncate(post.content, length: 200) %></p>
</div>

<!-- Usage -->
<%= render @posts %>
<%= render 'post', post: @post %>
<%= render partial: 'posts/post', collection: @posts, as: :post %>
```

### Helpers
```ruby
# app/helpers/application_helper.rb
module ApplicationHelper
  def page_title(title = nil)
    if title.present?
      "#{title} - My Rails App"
    else
      "My Rails App"
    end
  end
  
  def flash_class(type)
    case type.to_s
    when 'notice' then 'alert-info'
    when 'alert', 'error' then 'alert-danger'
    when 'success' then 'alert-success'
    else 'alert-info'
    end
  end
  
  def current_user_owns?(resource)
    user_signed_in? && resource.user == current_user
  end
end

# app/helpers/posts_helper.rb
module PostsHelper
  def post_status_badge(post)
    if post.published?
      content_tag :span, "Published", class: "badge badge-success"
    else
      content_tag :span, "Draft", class: "badge badge-secondary"
    end
  end
  
  def reading_time(content)
    words = content.split.size
    minutes = (words / 200.0).ceil
    "#{minutes} min read"
  end
end
```

## Database Migrations

### Creating Migrations
```ruby
# Generate migration
rails generate migration CreatePosts title:string content:text published:boolean user:references

# Generated migration
class CreatePosts < ActiveRecord::Migration[7.0]
  def change
    create_table :posts do |t|
      t.string :title, null: false
      t.text :content, null: false
      t.boolean :published, default: false
      t.references :user, null: false, foreign_key: true
      
      t.timestamps
    end
    
    add_index :posts, [:published, :created_at]
    add_index :posts, :user_id
  end
end

# Add column migration
rails generate migration AddSlugToPosts slug:string:index

class AddSlugToPosts < ActiveRecord::Migration[7.0]
  def change
    add_column :posts, :slug, :string
    add_index :posts, :slug, unique: true
  end
end

# Join table migration
rails generate migration CreateJoinTablePostsTags posts tags

class CreateJoinTablePostsTags < ActiveRecord::Migration[7.0]
  def change
    create_join_table :posts, :tags do |t|
      t.index [:post_id, :tag_id]
      t.index [:tag_id, :post_id]
    end
  end
end

# Run migrations
rails db:migrate
rails db:rollback
rails db:migrate:status
```

## Forms and Validations

### Form Helpers
```erb
<!-- app/views/posts/_form.html.erb -->
<%= form_with model: @post, local: true do |form| %>
  <% if @post.errors.any? %>
    <div class="alert alert-danger">
      <h4><%= pluralize(@post.errors.count, "error") %> prohibited this post from being saved:</h4>
      <ul>
        <% @post.errors.full_messages.each do |message| %>
          <li><%= message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>
  
  <div class="form-group">
    <%= form.label :title %>
    <%= form.text_field :title, class: "form-control #{'is-invalid' if @post.errors[:title].any?}" %>
    <% if @post.errors[:title].any? %>
      <div class="invalid-feedback">
        <%= @post.errors[:title].first %>
      </div>
    <% end %>
  </div>
  
  <div class="form-group">
    <%= form.label :content %>
    <%= form.text_area :content, rows: 10, class: "form-control" %>
  </div>
  
  <div class="form-group">
    <%= form.label :category_id, "Category" %>
    <%= form.collection_select :category_id, Category.all, :id, :name, 
                              { prompt: "Select a category" }, 
                              { class: "form-control" } %>
  </div>
  
  <div class="form-check">
    <%= form.check_box :published, class: "form-check-input" %>
    <%= form.label :published, "Published", class: "form-check-label" %>
  </div>
  
  <div class="form-group">
    <%= form.label :tag_ids, "Tags" %>
    <%= form.collection_check_boxes :tag_ids, Tag.all, :id, :name do |b| %>
      <div class="form-check">
        <%= b.check_box(class: "form-check-input") %>
        <%= b.label(class: "form-check-label") %>
      </div>
    <% end %>
  </div>
  
  <%= form.submit class: "btn btn-primary" %>
<% end %>
```

### Model Validations
```ruby
class Post < ApplicationRecord
  validates :title, presence: true, 
                   length: { minimum: 5, maximum: 100 },
                   uniqueness: { case_sensitive: false }
  
  validates :content, presence: true, 
                     length: { minimum: 10 }
  
  validates :user, presence: true
  
  validate :title_cannot_be_spam
  validate :content_word_count
  
  private
  
  def title_cannot_be_spam
    if title.present? && title.downcase.include?('spam')
      errors.add(:title, "cannot contain spam")
    end
  end
  
  def content_word_count
    if content.present? && content.split.size < 5
      errors.add(:content, "must have at least 5 words")
    end
  end
end

# Custom validator
class EmailValidator < ActiveModel::EachValidator
  def validate_each(record, attribute, value)
    unless value =~ /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]{2,})\z/i
      record.errors.add attribute, (options[:message] || "is not an email")
    end
  end
end

class User < ApplicationRecord
  validates :email, presence: true, email: true
end
```

## Authentication

### Devise Setup
```ruby
# Add to Gemfile
gem 'devise'

# Install
rails generate devise:install
rails generate devise User
rails db:migrate

# Generate views
rails generate devise:views

# User model
class User < ApplicationRecord
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable
end

# Controller helpers
class PostsController < ApplicationController
  before_action :authenticate_user!, except: [:index, :show]
  
  def create
    @post = current_user.posts.build(post_params)
    # ...
  end
end

# View helpers
<% if user_signed_in? %>
  <p>Welcome, <%= current_user.email %>!</p>
  <%= link_to "Logout", destroy_user_session_path, method: :delete %>
<% else %>
  <%= link_to "Login", new_user_session_path %>
<% end %>
```

## Testing

### RSpec Tests
```ruby
# spec/rails_helper.rb
require 'spec_helper'
ENV['RAILS_ENV'] ||= 'test'
require_relative '../config/environment'
abort("The Rails environment is running in production mode!") if Rails.env.production?
require 'rspec/rails'

RSpec.configure do |config|
  config.fixture_path = "#{::Rails.root}/spec/fixtures"
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  config.filter_rails_from_backtrace!
end

# spec/models/post_spec.rb
RSpec.describe Post, type: :model do
  describe "validations" do
    it { should validate_presence_of(:title) }
    it { should validate_presence_of(:content) }
    it { should validate_length_of(:title).is_at_most(100) }
  end
  
  describe "associations" do
    it { should belong_to(:user) }
    it { should have_many(:comments) }
  end
  
  describe "scopes" do
    let!(:published_post) { create(:post, published: true) }
    let!(:draft_post) { create(:post, published: false) }
    
    it "returns only published posts" do
      expect(Post.published).to include(published_post)
      expect(Post.published).not_to include(draft_post)
    end
  end
end

# spec/controllers/posts_controller_spec.rb
RSpec.describe PostsController, type: :controller do
  describe "GET #index" do
    it "returns a success response" do
      get :index
      expect(response).to be_successful
    end
    
    it "assigns @posts" do
      post = create(:post)
      get :index
      expect(assigns(:posts)).to include(post)
    end
  end
  
  describe "POST #create" do
    context "with valid parameters" do
      it "creates a new Post" do
        expect {
          post :create, params: { post: attributes_for(:post) }
        }.to change(Post, :count).by(1)
      end
    end
  end
end

# spec/factories/posts.rb
FactoryBot.define do
  factory :post do
    title { Faker::Lorem.sentence }
    content { Faker::Lorem.paragraphs(number: 3).join("\n") }
    published { false }
    user
    
    trait :published do
      published { true }
    end
    
    factory :published_post, traits: [:published]
  end
end
```

## Rails Commands

### Common Commands
```bash
# Generators
rails generate controller Posts index show new create edit update destroy
rails generate model Post title:string content:text user:references
rails generate migration AddPublishedToPosts published:boolean
rails generate scaffold Post title:string content:text published:boolean

# Database
rails db:create
rails db:migrate
rails db:seed
rails db:rollback
rails db:reset
rails db:drop

# Console
rails console
rails c

# Routes
rails routes
rails routes -g posts

# Server
rails server
rails s -p 4000

# Testing
rails test
bundle exec rspec

# Assets
rails assets:precompile
rails assets:clobber

# Cache
rails dev:cache
```

---

## Resources
- [Official Ruby on Rails Guides](https://guides.rubyonrails.org)
- [Ruby on Rails API Documentation](https://api.rubyonrails.org)
- [Rails Tutorial](https://www.railstutorial.org)
- [RailsCasts](http://railscasts.com)
- [GoRails](https://gorails.com)

---
*Originally compiled from various sources. Contributions welcome!*