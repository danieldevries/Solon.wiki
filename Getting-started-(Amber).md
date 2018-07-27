Add to your `config/application.cr`

```crystal
require "../src/policies/**"
```

Then create a policy in `src/policies/`

```crystal
class PostPolicy < Solon::Policy
  register User, Post

  def update?
    true
  end

  def create?
    @user.admin?
  end

  def destroy?
    @user.admin? || @record.draft?
  end
end
```

Then require Solon in your application controller and include the helpers:

```crystal
require "solon"

class ApplicationController < Amber::Controller::Base
  include Solon::Helpers
end
```

```crystal
class ApplicationController < Amber::Controller::Base
  def create
    post = Post.new(post_params.validate!)
    user = current_user
    unless authorize(user, post, "create?")
       flash["danger"] = "Unauthorized to edit this post"
       redirect_to "/"
    end
    if post.valid? && post.save
    # ...
  end
end
```
