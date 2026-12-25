source 'https://rubygems.org'

# The relaton monorepo supplies both the IEEE flavor (Relaton::Ieee::DataFetcher,
# INDEXFILE = "index-v2") and the vendored index engine (Relaton::Index).
gem 'relaton', git: 'https://github.com/relaton/relaton.git', branch: 'main'
gem 'pubid',   git: 'https://github.com/metanorma/pubid.git',  branch: 'main'

group :test do
  gem 'rspec'
end

# relaton-fetch is the producer side: the shared crawler workflow
# (relaton/support crawler.yml) runs `bundle exec relaton-fetch <dataset>`
# once this line is present instead of `bundle exec ruby crawler.rb`.
# Revert this line to roll back.
gem "relaton-fetch", git: "https://github.com/relaton/relaton-fetch.git", branch: "main"
