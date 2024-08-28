
## ip 路由管理

要使用 `ip` 命令删除特定的路由，你需要知道要删除的路由的具体信息。路由通常由目的网络地址、子网掩码以及下一跳（网关）地址组成。以下是删除路由的步骤：

1. **确定要删除的路由**：
   首先，你需要确定要删除的路由。可以使用 `ip route show` 或 `route -n` 命令查看当前的路由表。

   ```bash
   ip route show
   ```

   或者

   ```bash
   route -n
   ```

2. **删除路由**：
   一旦你知道了要删除的路由，可以使用 `ip route del` 命令来删除它。你需要提供足够的信息来唯一确定这条路由，通常是目的网络地址和子网掩码。

   ```bash
   sudo ip route del <destination-network>/<netmask>
   ```

   将 `<destination-network>` 替换为要删除的路由的目的网络地址，`<netmask>` 替换为相应的子网掩码。

   例如，如果你想要删除到目的网络 `192.168.2.0` 且子网掩码为 `255.255.255.0` 的路由，你可以执行：

   ```bash
   sudo ip route del 192.168.2.0/24
   ```

   如果你的路由是通过特定的接口和下一跳添加的，你可能还需要指定这些参数：

   ```bash
   sudo ip route del <destination-network>/<netmask> via <next-hop-ip> dev <interface>
   ```

   将 `<next-hop-ip>` 替换为下一跳的IP地址，`<interface>` 替换为网络接口的名称。

3. **验证路由已被删除**：
   删除路由后，你可以再次使用 `ip route show` 或 `route -n` 命令来验证路由是否已经被删除。

   ```bash
   ip route show
   ```

   或者

   ```bash
   route -n
   ```

请注意，使用 `ip` 命令删除的路由在重启后不会保留。如果你希望这个更改在系统重启后依然有效，你需要将删除路由的命令添加到启动脚本或者网络配置文件中，以便在系统启动时自动执行。

To delete a default route (often referred to as a "default via item") from your routing table on an Ubuntu Server using the `ip` command, you would follow these steps:

1. **Identify the Default Route**: First, you need to identify the default route you want to delete. You can list all current routes with:

   ```bash
   ip route show
   ```

   Look for the line that says `default` or `default via <gateway-ip>`.

2. **Delete the Default Route**: Once you've identified the default route, you can delete it using the `ip route del` command. For a default route, you typically do not need to specify a network prefix since it's the catch-all route for all unspecified destinations:

   ```bash
   sudo ip route del default
   ```

   If your default route has a specific gateway, you would include that in the command:

   ```bash
   sudo ip route del default via <gateway-ip>
   ```

   Replace `<gateway-ip>` with the IP address of the gateway you wish to remove.

3. **Verify the Deletion**: After running the deletion command, you should verify that the default route has been removed:

   ```bash
   ip route show
   ```

   You should no longer see the default route listed in the output.

Keep in mind that deleting the default route can disconnect you from the internet or other networks if your server relies on it for routing traffic. Make sure you understand the implications of this change in your network configuration.

Also, note that routes added via the `ip` command are not persistent across reboots. If you want to make this change permanent, you would need to configure your network interface file or use a network management tool that supports persistent configuration on your system. For example, in `/etc/network/interfaces` or by using `netplan` if you are using a newer version of Ubuntu that utilizes this tool for network configuration.

If you're using `netplan`, you would modify the YAML configuration file for your network interface and then apply the changes with `netplan apply`. If you're not sure which tool your system uses, you can check the `/etc/netplan/` directory for `netplan` configurations or `/etc/network/interfaces` for traditional network interface configurations.


### add ip route

```
sudo ip route add default via 192.168.104.1 dev eth0 proto static metric 100 
```

## 如何永久添加或修改路由表

在较新的Ubuntu版本中，`/etc/sysconfig/network-scripts/` 目录已经被弃用，取而代之的是使用`/etc/network/`目录来配置网络设置。如果您想永久添加或修改路由表，可以在`/etc/network/interfaces`文件中设置静态路由，或者使用`netplan`配置文件（如果您的系统使用的是netplan进行网络配置）。

以下是使用`netplan`配置静态路由的方法：

1. 打开或创建一个`.yaml`配置文件，通常位于`/etc/netplan/01-netcfg.yaml`（您可以根据需要更改文件名，但路径应保持在`/etc/netplan/`下）。

2. 在该文件中添加路由配置。例如，要添加一个默认路由，您可以使用以下配置：

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.1.1
          on-link: true
```

在这个例子中，`enp3s0`是网络接口的名称，`192.168.1.100/24`是静态IP地址，`192.168.1.1`是网关的IP地址。

3. 保存并关闭文件。

4. 应用配置更改：

```bash
sudo netplan apply
```

如果您的系统使用的是传统的`/etc/network/interfaces`文件进行网络配置，您可以按照以下步骤添加静态路由：

1. 打开`/etc/network/interfaces`文件。

2. 在文件中添加以下行来配置默认路由：

```bash
auto eno1
iface eno1 inet static
    address 192.168.1.100
    netmask 255.255.255.0
    gateway 192.168.1.1
    up route add default gw 192.168.1.1
```

在这个例子中，`eno1`是网络接口的名称，`192.168.1.100`是静态IP地址，`192.168.1.1`是网关的IP地址。

3. 保存并关闭文件。

4. 重启网络服务以应用更改：

```bash
sudo systemctl restart networking
```

请注意，您需要根据您的系统配置和网络接口的实际名称来调整上述示例中的配置。您可以使用`ip addr`命令查看网络接口的名称。
