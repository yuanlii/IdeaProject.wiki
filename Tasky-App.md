Use Scala sbt to create a Task management app (Tasky)
- reference from [sbt tutorial](https://github.com/shekhargulati/52-technologies-in-2016/blob/master/02-sbt/README.md) with modification

## Setup local folder
```
$ mkdir tasky
$ cd tasky
```
Inside tasky folder, create a build.sbt file that stores the following information.
```
name := "tasky"
version := "0.1.0"
```
then you can run the sbt command:
```
$ sbt
```
sbt follows Maven project layout; create new folders:
```
$ mkdir -p src/main/scala
$ mkdir -p src/test/scala
```

## create new scala file
create a new Scala file HelloSbt.scala inside src/main/scala:
```
object HelloSbt extends App {
  println("Sbt says Hello!!")
}
```
from inside the sbt shell, run the following codes:
- first compile task
```
> compile
```
- then run the task
```
> run
```

## Set Scala version
Update the build.sbt with the scalaVersion setting.
```
name := "tasky"
version := "0.1.0"
scalaVersion := "2.11.6"
```
sbt will not pick any change in the build.sbt until you run the reload task. Execute the reload task to refresh the sbt shell with new build script:
- *important: each time make any changes to build.sbt, need to "reload" within sbt shell; after "reload" need to "compile"
```
> reload
```
```
> compile
```
## Building Tasky application
Create a new file datamodels.scala inside the src/main/scala
```
import java.time.LocalDate

case class Task(title: String, dueOn: LocalDate, tags: Seq[String] = Seq(), finished: Boolean = false)
```
sbt shell --> scala: inside sbt shell, enter "console"
```
> console
[info] Updating {file:/Users/shekhargulati/blogs/tasky/}tasky...
[info] Resolving jline#jline;2.12.1 ...
[info] Done updating.
[info] Compiling 3 Scala sources to /Users/shekhargulati/blogs/tasky/target/scala-2.11/classes...
[info] Starting scala interpreter...
[info]
Welcome to Scala version 2.11.6 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_60).
Type in expressions to have them evaluated.
Type :help for more information.

scala>
```
then can start using functions defined in Task class

Create a new scala file taskmanager.scala inside src/main/scala:
```
object TaskManager {

  def allTasksDueToday(tasks: List[Task]): List[Task] = Nil

}
```
So far, we have created a scala object TaskManager which defines a single method allTasksDueToday

## Add Dependencies
inside build.sbt, add the following:
```
libraryDependencies += "org.scalatest" % "scalatest_2.11" % "2.2.6" % "test"
```
## Run Tests
Create src/test/scala/TaskManagerSpec.scala, with the following codes:
```
import org.scalatest._

class TaskManagerSpec extends FlatSpec with Matchers {

  "An empty tasks list" should "have 0 tasks due today" in {
      val tasksDueToday = TaskManager.allTasksDueToday(List())
      tasksDueToday should have length 0
  }

}
```
inside sbt shell, execute the test:
```
> test
```
can also write more tests

## Using plugins
*important: first create a new file project/plugins.sbt and add the following content in it:
```
addSbtPlugin("org.scalastyle" %% "scalastyle-sbt-plugin" % "1.0.0")
```
can check the latest version of scalastyle from official website; if not the latest, might cause error!

after adding plugins, need to "reload" inside sbt shell, and "compile" again.

check the current scalastyle:
* what is scalastyle used for? Explanation sees [here](http://www.scalastyle.org/)
  * basically it's a tool to examine your Scala code and indicates potential problems with it

in order to check the scalastyle, first we need to generate the configuration file first using the following command:
```
→ sbt scalastyleGenerateConfig
```
then we can check the quality of our code, using the following command:
```
→ sbt scalastyle
```

## View dependency graph
To use the plugin, first add the plugin to project/plugins.sbt:
```
addSbtPlugin("net.virtual-void" % "sbt-dependency-graph" % "0.9.2")
```
can check the latest version [here](https://github.com/jrudolph/sbt-dependency-graph); same as before, if not using the most updated version, error might arise.

after adding the plugin, next step is to "reload"in sbt shell. Then enter the following in sbt shell:
```
> dependencyTree
```



