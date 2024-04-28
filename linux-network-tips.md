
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
