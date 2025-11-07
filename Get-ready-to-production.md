# As RubyGem

- Fork this project to be a rubygem package
- add gemspec
- add github workflow to run rspec and build the ruby gem

# As webservice
## Deployment and container
- Configure a domain
- [setup Amazon Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/GettingStarted.html)
- add sinatra and puma to gemfile
- [setup beanstalk to the project](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ruby-sinatra-tutorial.html)
- [setup github workflow to run rspec and deploy](https://medium.com/scalereal/set-up-ci-cd-for-rails-app-using-github-actions-aws-beanstalk-%EF%B8%8F-1df0e2e3cbb9)

## Other Services
- [setup cloudWatch to logging](https://github.com/aws/aws-sdk-ruby)
- [setup sentry for exceptions](https://docs.sentry.io/platforms/ruby/)

