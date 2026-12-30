---
Title: Layout and Systems v2
Weight: 1
---
<style>
h3 {
    clear: both;
    padding-top: 1em;
}
</style>

Labinator is made from a bunch of cheap parts bolted to a board, but what is interesting is how all of the parts come together to do fun stuff. On this page you will find some details about where each of the systems physical sit on the Labinator board, how they are physically wired, and how they are configured.

{{<image path="images/layout.png" width=720 alt="Labinator Layout" >}}

The images trace cables with the color key of <span style="color:red">power</span>, <span style="color:green">network</span>, <span style="color:blue">power toggle</span>.

{{% details title="Node BIOS settings"}}
Changes from stock BIOS configuration
* Advanced
  * Network
    * Enabled, both (reboot to pick up changes)
* Boot
  * Quiet disabled
  * Fast disabled
  * Uefi boot priorities
    * IPv4
    * Disk
    * IPv6
  * Order
    * Uefi network
    * Network
    * SD
    * HD
{{% /details %}}

### Wally
{{<image path="images/layout-export-wally.png" height=250 class="layoutpic">}}
* IP: 192.168.122.1
* Power: 5v port 1
* Net: Port 8
* OS: [FriendlyWRT](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R3S#Official_image) (FriendlyElec's OpenWRT build)
* Location: Left side of bottom board
{{% details title="Configuration" %}}
* Passwords
  * root - `root:wally`
```bash
screen /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A5069RR4-if00-port0 1500000
root
password

# Reset root password
echo 'wally
wally' | passwd

# Add post-init scripts here
echo '
exit 0
' > /etc/rc.local

# Packages
if [ "$(opkg list-installed | grep -c prometheus)" -lt 1 ]; then
  opkg install prometheus-node-exporter-lua prometheus-node-exporter-lua-nat_traffic prometheus-node-exporter-lua-netstat prometheus-node-exporter-lua-openwrt
fi

if [ "$(opkg list-installed | grep -c luci-mod-rpc)" -lt 1 ]; then
  opkg install luci-mod-rpc
fi

if [ "$(opkg list-installed | grep -c luci-proto-wireguard)" -lt 1 ]; then
  opkg install wireguard-tools luci-proto-wireguard
fi

if [ "$(opkg list-installed | grep -c mt7601u)" -lt 1 ]; then
  opkg install kmod-mt7601u mt7601u-firmware
  test -f /lib/firmware/mt7601u.bin || ln -sf /lib/firmware/mediatek/mt7601u.bin /lib/firmware/mt7601u.bin
fi


# Login
uci set dropbear.@dropbear[0].PasswordAuth='on'
uci set dropbear.@dropbear[0].RootPasswordAuth='on'

# Set LAN IP and disable dhcp on LAN
uci set network.lan.ipaddr='192.168.122.1'
uci set dhcp.lan.ignore='1'

# Ensure WAN is DHCP
uci set network.wan.proto='dhcp'

# Set system params
uci set system.@system[0].hostname='wally'
uci set system.@system[0].zonename='UTC'
uci del system.@system[0].timezone 2>/dev/null || true
uci set system.ntp=timeserver
uci set system.ntp.use_dhcp='0'
uci set system.ntp.server='192.168.122.3'

# Syslog to boss
uci set system.@system[0].log_proto='tcp'
uci set system.@system[0].log_port='601'
uci set system.@system[0].log_ip='192.168.122.3'
uci set system.@system[0].conloglevel='8'
uci set system.@system[0].cronloglevel='5'

# Wireless & WWAN interface
uci del network.wwan.device 2>/dev/null || true
uci set network.wwan=interface
uci set network.wwan.proto='dhcp'
uci commit network

uci set wireless.radio0='wifi-device'
uci set wireless.radio0.type='mac80211'
uci set wireless.radio0.path='platform/usbhost/fd000000.usb/xhci-hcd.0.auto/usb1/1-1/1-1:1.0'
uci set wireless.radio0.band='2g'
uci set wireless.radio0.channel='auto'
uci set wireless.radio0.country='US'
uci del wireless.radio0.disabled 2>/dev/null || true
uci del wireless.radio0.mode 2>/dev/null || true

uci set wireless.wifi0='wifi-iface'
uci set wireless.wifi0.device='radio0'
uci set wireless.wifi0.mode='sta'
uci set wireless.wifi0.network='wwan'
uci set wireless.wifi0.encryption='psk2'
uci set wireless.wifi0.ssid='Danimal-Guest'
uci set wireless.wifi0.key='REDACTED'
uci del wireless.wifi0.ifname 2>/dev/null || true
uci commit wireless

# Wireguard
if [ ! -f /etc/wireguard/wgclient.key ];then
  test -d /etc/wireguard || mkdir /etc/wireguard
  touch /etc/wireguard/wgclient.key
  chmod 600 /etc/wireguard/wgclient.key
  wg genkey | tee /etc/wireguard/wgclient.key | wg pubkey > /etc/wireguard/wgclient.pub
fi

uci -q delete network.wg0
uci set network.wg0="interface"
uci set network.wg0.proto="wireguard"
uci set network.wg0.private_key="$(cat /etc/wireguard/wgclient.key)"
uci add_list network.wg0.addresses="192.168.254.6/32"

uci -q delete network.wgpeer
uci set network.wgpeer="wireguard_wg0"
uci set network.wgpeer.description="WAN-Tunnel-Peer"
uci set network.wgpeer.public_key="+E5owoaF8yPAsbpui9KxXT55FmxuuUcH907MUPDseAU="
uci set network.wgpeer.endpoint_host="bitnebula.com"
uci set network.wgpeer.endpoint_port="51194"
uci set network.wgpeer.route_allowed_ips="1"
uci set network.wgpeer.persistent_keepalive="25"
uci add_list network.wgpeer.allowed_ips="192.168.254.2/32"

# Node exporter
uci set prometheus-node-exporter-lua.main.listen_interface='lan'
uci set prometheus-node-exporter-lua.main.listen_port='9100'

# Commit network/wireless/system/dropbear/prometheus BEFORE validating firewall
uci commit
uci commit network
/etc/init.d/network reload
ifdown wg0
ifup wg0

cat << 'EOF' > /root/setup-firewall.sh
#!/bin/sh
set -ex

BACKUP="/tmp/firewall.backup.$(date +%s)"
cp /etc/config/firewall "$BACKUP"
echo "[*] Backed up current firewall config to $BACKUP"

# 1. Clear any uncommitted UCI state and write clean base UCI sections
rm -f /tmp/.uci/firewall
cat << 'BASE' > /etc/config/firewall
config defaults
	option input 'DROP'
	option output 'ACCEPT'
	option forward 'DROP'
	option synflood_protect '1'

config zone
	option name 'lan'
	list network 'lan'
	option input 'DROP'
	option output 'ACCEPT'
	option forward 'DROP'
	option log '1'

config zone
	option name 'wan'
	list network 'wan'
	list network 'wan6'
	option input 'DROP'
	option output 'ACCEPT'
	option forward 'DROP'
	option masq '1'
	option mtu_fix '1'
	option log '1'
BASE

# 2. Configure WWAN zone (idempotent named section)
uci set firewall.wwan=zone
uci set firewall.wwan.name='wwan'
uci set firewall.wwan.masq='1'
uci set firewall.wwan.log='1'
uci set firewall.wwan.input='DROP'
uci set firewall.wwan.output='ACCEPT'
uci set firewall.wwan.forward='DROP'
uci set firewall.wwan.network='wwan'

# 3. Allow ONLY Boss (192.168.122.3) out to WAN
uci add firewall rule
uci set firewall.@rule[-1].name='Allow-Boss-WAN'
uci set firewall.@rule[-1].src='lan'
uci set firewall.@rule[-1].src_ip='192.168.122.3'
uci set firewall.@rule[-1].dest='wan'
uci set firewall.@rule[-1].proto='all'
uci set firewall.@rule[-1].target='ACCEPT'

# 4. Router INPUT rules (LuCI on all interfaces, SSH & Node Exporter on LAN)
uci add firewall rule
uci set firewall.@rule[-1].name='Web-UI'
uci set firewall.@rule[-1].proto='tcp'
uci set firewall.@rule[-1].src='*'
uci set firewall.@rule[-1].dest_port='443'
uci set firewall.@rule[-1].target='ACCEPT'

uci add firewall rule
uci set firewall.@rule[-1].name='LAN-SSH'
uci set firewall.@rule[-1].proto='tcp'
uci set firewall.@rule[-1].src='lan'
uci set firewall.@rule[-1].dest_port='22'
uci set firewall.@rule[-1].target='ACCEPT'

uci add firewall rule
uci set firewall.@rule[-1].name='Node Exporter'
uci set firewall.@rule[-1].proto='tcp'
uci set firewall.@rule[-1].src='lan'
uci set firewall.@rule[-1].dest_port='9100'
uci set firewall.@rule[-1].target='ACCEPT'

# 5. Port forwards to Boss (192.168.122.3) - DNAT redirects only
for SPEC in \
  "Boss SSH:22:22" \
  "Boss Grafana:3000:3000" \
  "Boss Loki:3100:3100" \
  "Boss VNC:5900:5900" \
  "Boss Prometheus:9090:9090"
do
  NAME="${SPEC%%:*}"
  REST="${SPEC#*:}"
  SPORT="${REST%%:*}"
  DPORT="${REST##*:}"

  uci add firewall redirect
  uci set firewall.@redirect[-1].name="$NAME"
  uci set firewall.@redirect[-1].src='wan'
  uci set firewall.@redirect[-1].src_dport="$SPORT"
  uci set firewall.@redirect[-1].dest='lan'
  uci set firewall.@redirect[-1].dest_ip='192.168.122.3'
  uci set firewall.@redirect[-1].dest_port="$DPORT"
  uci set firewall.@redirect[-1].proto='tcp'
  uci set firewall.@redirect[-1].target='DNAT'
done

# 6. Lab VNC port forwards (192.168.122.11 - 192.168.122.69)
for i in $(seq 1 6); do
  IP="192.168.122.1${i}"
  for j in $(seq 1 9); do
    PORT="59${i}${j}"
    VNCPORT=$((5900 + j))

    uci add firewall redirect
    uci set firewall.@redirect[-1].name="Lab VNC $PORT"
    uci set firewall.@redirect[-1].src='wan'
    uci set firewall.@redirect[-1].src_dport="$PORT"
    uci set firewall.@redirect[-1].dest='lan'
    uci set firewall.@redirect[-1].dest_ip="$IP"
    uci set firewall.@redirect[-1].dest_port="$VNCPORT"
    uci set firewall.@redirect[-1].proto='tcp'
    uci set firewall.@redirect[-1].target='DNAT'
  done
done

# 7. Commit to /etc/config/firewall and validate syntax BEFORE applying
uci commit firewall
echo "[*] Validating ruleset with fw4 check..."
if ! fw4 check; then
  echo "[!] Validation failed! Restoring $BACKUP..."
  cp "$BACKUP" /etc/config/firewall
  exit 1
fi

# 8. Start 60-second dead-man's rollback timer before reloading live firewall
(
  sleep 60
  if [ -f "$BACKUP" ]; then
    cp "$BACKUP" /etc/config/firewall
    /etc/init.d/firewall restart
    logger -t firewall-failsafe "Reverted firewall config from $BACKUP after timeout"
  fi
) &
ROLLBACK_PID=$!

echo "[*] Reloading firewall..."
/etc/init.d/firewall restart
echo f > /proc/net/nf_conntrack 2>/dev/null || true

echo ""
echo "[+] Firewall applied! You have 60 seconds to confirm access."
echo "[+] Press ENTER now to confirm and cancel the automatic rollback:"
read -r _
kill "$ROLLBACK_PID" 2>/dev/null || true
rm -f "$BACKUP"
echo "[+] Confirmed! Backup removed and new firewall configuration is permanent."
EOF

chmod +x /root/setup-firewall.sh && /root/setup-firewall.sh

uci -q del_list firewall.@zone[1].network=wg0
uci add_list firewall.@zone[1].network=wg0
uci -q del_list firewall.@zone[1].network=wwan
uci add_list firewall.@zone[1].network=wwan
uci commit firewall
/etc/init.d/firewall reload
wifi reload

uci commit
sync
reboot

```
{{% /details %}}

### Boss
{{<image path="images/layout-export-boss.png" height=250 class="layoutpic">}}
* IP: 192.168.122.3
* Power: 12v port 2
* Relay: Port 7
* Net: Port 7
* OS: Debian GNU Linux
* Location: Back right of bottom board
{{% details title="Ports" %}}
* USB side, top: USB Hub
  * Hub port 1: Wally FTDI (top port)
  * Hub port 2: Relayinator FTDI
  * Hub port 3: Statusinator USB
  * Hub port 4: Power for VGA -> HDMI adapter (bottom port)
* USB side, bottom: TP-Link UE306 GBe
* USB top, top: Top screen touch interface
* USB top, bottom: Bottom screen touch interface
* Serial:
  * Wally: /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A5069RR4-if00-port0
  * Relayinator: /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A50285BI-if00-port0
  * Statusinator: /dev/serial/by-id/usb-Espressif_USB_JTAG_serial_debug_unit_98:3D:AE:E9:29:08-if00
{{% /details %}}
{{% details title="Configuration" %}}
* Exposed Ports
  * 22/tcp: ssh
  * 3000/tcp: grafana UI
  * 3100/tcp: grafana Loki
  * 5900/tcp: VNC
  * 9090/tcp: prometheus
* Passwords
  * users
    * `root:l@b1naTor`
    * `boss:boss`
  * grafana - `admin:admin`
  * vnc - `boss`
{{% /details %}}


### Switch
{{<image path="images/layout-export-switch.png" height=250 class="layoutpic">}}
* IP: 192.168.2.2
* Power: 12v port 3
* Net: N/A
* OS: N/A
* Location: Front right of bottom board
{{% details title="Configuration" %}}
* Passwords
  * `admin:admin`
{{% /details %}}


### Relayinator
{{<image path="images/layout-export-relayinator.png" height=250 class="layoutpic">}}
* IP: N/A
* Power: 12v hardwired
* Net: N/A
* OS: [custom](/docs/subprojects/relayinator/)
* Location: Middle left of bottom board


### Statusinator
{{<image path="images/layout-export-statusinator.png" height=250 class="layoutpic">}}
* IP: N/A
* Power: 5v USB from USB hub
* Net: N/A
* OS: [custom](/docs/subprojects/statusinator/)
* Location: Back right of top board


### Node 1
{{<image path="images/layout-export-node1.png" height=250 class="layoutpic">}}
* IP: 192.168.122.11
* Power: 12v bus
* Relay: Port 1
* Net: Port 1


### Node 2
{{<image path="images/layout-export-node2.png" height=250 class="layoutpic">}}
* IP: 192.168.122.12
* Power: 12v bus
* Relay: Port 2
* Net: Port 2


### Node 3
{{<image path="images/layout-export-node3.png" height=250 class="layoutpic">}}
* IP: 192.168.122.13
* Power: 12v bus
* Relay: Port 3
* Net: Port 3


### Node 4
{{<image path="images/layout-export-node4.png" height=250 class="layoutpic">}}
* IP: 192.168.122.14
* Power: 12v bus
* Relay: Port 4
* Net: Port 4


### Node 5
{{<image path="images/layout-export-node5.png" height=250 class="layoutpic">}}
* IP: 192.168.122.15
* Power: 12v bus
* Relay: Port 5
* Net: Port 5


### Node 6
{{<image path="images/layout-export-node6.png" height=250 class="layoutpic">}}
* IP: 192.168.122.16
* Power: 12v bus
* Relay: Port 6
* Net: Port 6
