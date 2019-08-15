 - https://www.javaguides.net/p/hibernate-tutorial.html
-https://www.tutorialspoint.com/hibernate/hibernate_quick_guide.htm

8/15/19
[Hibernate Getting Started Guide](https://docs.jboss.org/hibernate/orm/current/quickstart/html_single/)
* The Mapping File (one of the ways to provide Hibernate with instructions)
  * Each class that will be saved in a database has a .hbm.xml file that acts as a mapping file.
  * `<id>` defines a class property as the access key
  * `<property>` defines how properties are saved
* Issues
  * NativeApiIllustrationTest (comes with the code for this startup guide, a test that demonstrates basic hibernate setup and usage) fails. Haven't touched anything in the project files at this point. java.lang.NoClassDefFoundError: javax/xml/bind/JAXBException. Seems to be related to the version of
    * Solved with this [StackOverflow answer](https://stackoverflow.com/a/48136912/9572506), but the terminal gives warnings about this not working in the future