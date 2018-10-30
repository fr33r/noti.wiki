[so... tabs or spaces?](https://softwareengineering.stackexchange.com/questions/57/tabs-versus-spaces-what-is-the-proper-indentation-character-for-everything-in-e)

![](https://media.giphy.com/media/l0IylSajlbPRFxH8Y/giphy.gif)

### Enforcing a Standard Set of Conventions
When it comes to formatting code, every engineer will have a bushel of preferences. Often times these formatting choices have benefits deeply rooted in pragmatism, while others have been the source of holy wars. Finally, there reaches in a point in a programmers career where they realize that every codebase is different, and the way code is formatted is up to either formal policies enforced by an entire organization, or more casual guidelines upheld by team members.

For `noti`, we have chosen to adopt [Google's Java style guide](https://google.github.io/styleguide/javaguide.html). Google has invested a fair share of time drafting style guides for [many languages other than Java](https://github.com/google/styleguide), and even provide tools to reformat the code ([here is one for Java](https://github.com/google/google-java-format)) according to their style guides.

#### Benefits
By choosing a more commonly adopted set of conventions, the benefits include:
- shields the codebase from disperse personal preferences, opinions, and bias of the contributing engineers
- prevents conflicting outlooks from contributing engineers to impact productivity
- displaces any displeasure with the conventions away from any contributing engineer
- programmatic enforcement of the conventions using available tools
- an actively maintained set of guidelines owned by an authoritative source

### Automatic Enforcement
Instead of having to ensure you write your code in a way that conforms to Google's Java style guide, we decided the automate the formatting process by utilizing a [Maven plugin](https://github.com/coveo/fmt-maven-plugin) to do the job automatically.

You should be able to get by without ever needing to worry about formatting your code. The formatting is automatically applied when executing common Maven commands such as `mvn compile` and `mvn package`. If you want to simply format your code without performing any other operation, invoke the following command within the root directory of the project:

`mvn com.coveo:fmt-maven-plugin:format`
