# playbook 
## 执行playbook 中带有特定 tag 的任务 

```
ansible-playbook playbook.yml --tags "package1,package2"

```

## what's ansible role and how to use it

Ansible Role 是一种特殊的文件结构，用于按照层次化和结构化的方式组织Ansible Playbook。它允许用户复用代码、模板、变量和任务，以便于管理和维护复杂的自动化场景。一个Role通常包含以下目录结构：

- **tasks**: 存放任务定义，至少包含一个`main.yml`文件，也可以包含其他任务文件，通过`include`引入。
- **handlers**: 存放触发器，通常包含`main.yml`文件，定义了在某些任务执行后需要执行的动作。
- **templates**: 存放Jinja2模板文件，供模板任务使用。
- **files**: 存放由`copy`或`script`模块调用的文件。
- **vars**: 存放变量定义，至少包含一个`main.yml`文件。
- **defaults**: 包含默认变量的`main.yml`文件，这些变量可以被子角色覆盖。
- **meta**: 包含角色依赖和其他元数据的`main.yml`文件。
- **library**: 可以包含自定义Ansible模块。
- **lookup_plugins**: 可以包含自定义查找插件。

使用Ansible Role时，你可以在Playbook中通过`roles`关键字引入角色，例如：
```yaml
- hosts: all
  roles:
    - common
    - webserver
```
此外，也可以使用`include_role`或`import_role`在Playbook的tasks中动态或静态地引入角色。角色可以包含依赖关系，通过在角色的`meta/main.yml`文件中定义`dependencies`来实现自动拉入其他角色。

角色的创建和使用可以极大地简化Playbook的编写，提高代码复用性，并且有助于维护复杂的自动化任务。通过将不同的配置和任务分割成独立的模块，可以更加灵活地管理和扩展自动化流程。
