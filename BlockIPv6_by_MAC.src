# =======================================================================================
# Script: Block IPv6 for a list of MAC addresses
# Version: 4.0 (Final, Validated)
#
# 功能:
#   此脚本会为下方列表中的每一个 MAC 地址，在 IPv6 防火墙中添加两条 'drop' 规则，
#   一条在 'forward' 链，另一条在 'input' 链，从而彻底阻止这些设备使用 IPv6。
#
# 特点:
#   - 易于维护: 只需在指定区域以“一人一行”的格式管理 MAC 地址列表。
#   - 幂等性: 脚本可安全地反复运行，它会自动检查并跳过已存在的规则，绝不重复添加。
#   - 日志清晰: 脚本的每一步操作都会在 Log 中输出信息，方便跟踪。
#
# 使用须知 (重要!):
#   1. 初始化数组必须使用 ':local macListToBlock [:toarray ""]'。
#      这会创建一个非空的、包含一个空元素的数组，后续的 :set 命令才能正常工作。
#   2. 添加 MAC 地址的 ':set' 命令所在行，末尾绝对不能有 '#...' 形式的行内注释。
#      所有备注都必须像下方示例一样，写在独立的行上。
# =======================================================================================


# --- [用户配置区域] ---
# --- 您唯一需要修改的就是这里 ---

# 1. 初始化一个用于追加操作的数组变量 (请勿修改此行)
:local macListToBlock [:toarray ""]

# 2. 在下方添加您要阻止的设备。
#    推荐格式为：先写一行注释，再写一行 :set 命令。

# 设备示例 1: 张三的笔记本
:set macListToBlock ($macListToBlock, "D0:88:0C:60:38:45")

# 设备示例 2: 客厅的电视
:set macListToBlock ($macListToBlock, "1C:3C:78:73:D6:65")

# 设备示例 3 (临时禁用): 要暂时允许某设备，只需在 :set 命令前加 '#'
# :set macListToBlock ($macListToBlock, "AA:BB:CC:DD:EE:FF")


# --- [用户配置区域结束] ---


# =======================================================================================
# --- 脚本主体部分 (无需修改) ---
# =======================================================================================
:log info "[IPv6 Block Script] Starting..."

# 循环遍历列表中的每一个 MAC 地址
:foreach mac in=$macListToBlock do={
    # 跳过由数组初始化产生的第一个空元素，确保只处理有效的 MAC 地址
    :if ([:len $mac] > 0) do={
        :local macAddress $mac
        # 为防火墙规则创建一个统一、清晰的备注
        :local commentText ("Block-IPv6-by-Script: " . $macAddress)

        # --- 处理 forward 链 ---
        # (forward 链负责拦截设备与互联网之间的 IPv6 流量)
        :if ([:len [/ipv6 firewall filter find where chain="forward" and src-mac-address=$macAddress]] = 0) do={
            /ipv6 firewall filter add action=drop chain="forward" src-mac-address=$macAddress comment=$commentText
            :log info ("[IPv6 Block Script] Added FORWARD drop rule for: " . $macAddress)
        } else={
            :log info ("[IPv6 Block Script] FORWARD drop rule for " . $macAddress . " already exists. Skipped.")
        }

        # --- 处理 input 链 ---
        # (input 链负责拦截设备与路由器本身之间的 IPv6 流量，如 DNS 请求)
        :if ([:len [/ipv6 firewall filter find where chain="input" and src-mac-address=$macAddress]] = 0) do={
            /ipv6 firewall filter add action=drop chain="input" src-mac-address=$macAddress comment=$commentText
            :log info ("[IPv6 Block Script] Added INPUT drop rule for: " . $macAddress)
        } else={
            :log info ("[IPv6 Block Script] INPUT drop rule for " . $macAddress . " already exists. Skipped.")
        }
    }
}

:log info "[IPv6 Block Script] Finished."
# =======================================================================================
