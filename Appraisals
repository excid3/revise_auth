appraise "rails-7-2" do
  gem "rails", "~> 7.2.4"
  gem "sqlite3", "~> 2.0"
  gem "minitest", "< 6.0"
end

appraise "rails-8-0" do
  gem "rails", "~> 8.0.0"
  gem "json", "< 3" # This Rails passes quirks_mode, which json 3 rejects
  gem "sqlite3", "~> 2.0"
end

appraise "rails-8-1" do
  gem "rails", "~> 8.1.0"
  gem "sqlite3", "~> 2.0"
end

appraise "rails-main" do
  gem "rails", github: "rails/rails"
  gem "sqlite3", "~> 2.0"
end
