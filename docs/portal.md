# Interactive Lab Portal

Work through the labs in order. Tick each step as you complete it, and check your
output against the **expected result** shown for every command. Progress is saved
in this browser.

<div id="eitalf-portal"></div>

<style>
#eitalf-portal{margin-top:1rem}
.portal-bar-wrap{height:8px;background:var(--md-default-fg-color--lightest,#e6e6e6);border-radius:999px;overflow:hidden;margin:.5rem 0 1.25rem}
#portal-bar{height:100%;width:0;background:var(--md-primary-fg-color,#3f51b5);transition:width .3s}
.lab-card{border:1px solid var(--md-default-fg-color--lightest,#e0e0e0);border-radius:8px;margin-bottom:.6rem;overflow:hidden}
.lab-head{display:flex;align-items:center;gap:.75rem;width:100%;padding:.75rem 1rem;background:none;border:0;cursor:pointer;text-align:left;font:inherit;color:inherit}
.lab-head:hover{background:var(--md-default-fg-color--lightest,#f5f5f5)}
.lab-badge{display:inline-flex;align-items:center;justify-content:center;min-width:28px;height:28px;border-radius:50%;background:var(--md-primary-fg-color,#3f51b5);color:#fff;font-size:.8rem;font-weight:700;flex-shrink:0}
.lab-title{flex:1}
.lab-body{max-height:0;overflow:hidden;transition:max-height .3s ease}
.lab-inner{padding:0 1rem 1rem}
.lab-step{display:flex;gap:.6rem;align-items:flex-start;padding:.45rem 0;cursor:pointer}
.lab-step input{margin-top:.3rem;flex-shrink:0}
.step-body{flex:1}
.step-text{display:block}
.step-cmd{display:block;font-family:var(--md-code-font-family,monospace);font-size:.82rem;background:var(--md-code-bg-color,#f5f5f5);padding:.35rem .5rem;border-radius:4px;margin-top:.35rem;white-space:pre-wrap;word-break:break-word}
.step-exp{display:block;font-size:.8rem;margin-top:.3rem;padding-left:.6rem;border-left:3px solid #4caf50;opacity:.85}
.step-exp b{color:#4caf50}
.lab-check{margin-top:.9rem;background:var(--md-default-fg-color--lightest,#f0f4ff);border-radius:6px;padding:.7rem .85rem;font-size:.85rem}
.lab-done{font-size:.75rem;opacity:.6;margin-left:auto;padding-right:.5rem;flex-shrink:0}
.portal-reset{margin-top:1rem;font-size:.8rem;opacity:.7;background:none;border:1px solid currentColor;border-radius:4px;padding:.3rem .7rem;cursor:pointer;color:inherit}
</style>

<script>
const EITALF_LABS = [
 {
  "n": 1,
  "t": "VMware Workstation Setup",
  "steps": [
   {
    "s": "Install VMware Workstation Pro and create the folder structure.",
    "cmd": "mkdir C:\\VMware\\VMs & mkdir C:\\VMware\\ISOs",
    "exp": "Both directories created with no error."
   },
   {
    "s": "Set the VMware kernel drivers to Demand start so they do not run at boot.",
    "cmd": "sc config vmx86 start= demand",
    "exp": "[SC] ChangeServiceConfig SUCCESS"
   },
   {
    "s": "Confirm the driver is not running while no VM is powered on.",
    "cmd": "sc query vmx86",
    "exp": "STATE : 1  STOPPED"
   }
  ],
  "check": {
   "cmd": "sc query vmx86",
   "exp": "STATE : 1 STOPPED — the driver starts only when a VM runs."
  }
 },
 {
  "n": 2,
  "t": "Virtual Networking",
  "steps": [
   {
    "s": "Create the VMnet1 host-only network.",
    "cmd": "Virtual Network Editor → VMnet1 → Host-only → Subnet 192.168.5.0/24",
    "exp": "VMnet1 listed as Host-only with subnet 192.168.5.0."
   },
   {
    "s": "Disable DHCP on VMnet1 so all lab addressing is static.",
    "cmd": "Virtual Network Editor → VMnet1 → untick 'Use local DHCP service'",
    "exp": "The DHCP column for VMnet1 shows '-' (disabled)."
   },
   {
    "s": "Verify the host received its VMnet1 adapter address.",
    "cmd": "ipconfig",
    "exp": "VMware Network Adapter VMnet1 shows an IPv4 address in 192.168.5.0/24."
   }
  ],
  "check": {
   "cmd": "ipconfig",
   "exp": "The VMnet1 adapter is present on the 192.168.5.0/24 subnet."
  }
 },
 {
  "n": 3,
  "t": "Promote the Domain Controller",
  "steps": [
   {
    "s": "Install the AD DS and DNS Server roles.",
    "cmd": "Install-WindowsFeature AD-Domain-Services,DNS -IncludeManagementTools",
    "exp": "Success : True   Exit Code : Success"
   },
   {
    "s": "Promote the server to a domain controller for a new forest.",
    "cmd": "Install-ADDSForest -DomainName majorproject.local -InstallDns",
    "exp": "Prompts for a DSRM password, then reboots automatically."
   },
   {
    "s": "After the reboot, confirm the domain is running.",
    "cmd": "Get-ADDomain | Select-Object DNSRoot,DomainMode",
    "exp": "DNSRoot : majorproject.local"
   }
  ],
  "check": {
   "cmd": "nslookup majorproject.local",
   "exp": "Address: 192.168.5.2"
  }
 },
 {
  "n": 4,
  "t": "DNS Configuration",
  "steps": [
   {
    "s": "Confirm the forward lookup zone was created during promotion.",
    "cmd": "Get-DnsServerZone -Name majorproject.local",
    "exp": "ZoneName majorproject.local, ZoneType Primary, IsDsIntegrated True"
   },
   {
    "s": "Add an A-record for the Linux node, with its matching PTR.",
    "cmd": "Add-DnsServerResourceRecordA -ZoneName majorproject.local -Name linux-server -IPv4Address 192.168.5.130 -CreatePtr",
    "exp": "Returns to the prompt with no error."
   },
   {
    "s": "Create the reverse lookup zone so PTR queries resolve.",
    "cmd": "Add-DnsServerPrimaryZone -NetworkID 192.168.5.0/24 -ReplicationScope Domain",
    "exp": "Zone 5.168.192.in-addr.arpa created."
   },
   {
    "s": "Test forward resolution from a client.",
    "cmd": "nslookup linux-server.majorproject.local",
    "exp": "Name: linux-server.majorproject.local\nAddress: 192.168.5.130"
   }
  ],
  "check": {
   "cmd": "nslookup linux-server",
   "exp": "Address: 192.168.5.130"
  }
 },
 {
  "n": 5,
  "t": "Jumphost and RDP",
  "steps": [
   {
    "s": "Upgrade Windows 11 Home to Pro (Home cannot domain-join or accept RDP).",
    "cmd": "changepk.exe   (enter the generic Pro key)",
    "exp": "Windows restarts and reports edition Windows 11 Pro."
   },
   {
    "s": "Verify the edition changed.",
    "cmd": "winver",
    "exp": "The dialog shows 'Windows 11 Pro'."
   },
   {
    "s": "Enable Remote Desktop.",
    "cmd": "Set-ItemProperty 'HKLM:\\System\\CurrentControlSet\\Control\\Terminal Server' -Name fDenyTSConnections -Value 0",
    "exp": "No output; RDP now accepts inbound connections."
   },
   {
    "s": "Confirm the RDP listener is up.",
    "cmd": "netstat -an | findstr :3389",
    "exp": "TCP 0.0.0.0:3389   LISTENING"
   }
  ],
  "check": {
   "cmd": "RDP from a device on the home network",
   "exp": "Login succeeds as MAJORPROJECT\\Administrator."
  }
 },
 {
  "n": 6,
  "t": "Domain Join (Windows Node)",
  "steps": [
   {
    "s": "Generalise the cloned VM so it receives a unique SID.",
    "cmd": "C:\\Windows\\System32\\Sysprep\\sysprep.exe /generalize /oobe /reboot",
    "exp": "The VM reboots into out-of-box setup with a new SID."
   },
   {
    "s": "Confirm the SID is now unique.",
    "cmd": "whoami /user",
    "exp": "The SID differs from that of the source VM."
   },
   {
    "s": "Join the machine to the domain.",
    "cmd": "Add-Computer -DomainName majorproject.local -Credential majorproject\\Administrator -Restart",
    "exp": "Prompts for the password, then reboots."
   },
   {
    "s": "Verify domain membership after the reboot.",
    "cmd": "whoami",
    "exp": "majorproject\\administrator"
   }
  ],
  "check": {
   "cmd": "systeminfo | findstr /B /C:\"Domain\"",
   "exp": "Domain: majorproject.local"
  }
 },
 {
  "n": 7,
  "t": "NTP and Time Synchronisation",
  "steps": [
   {
    "s": "Set the correct time zone on every machine.",
    "cmd": "tzutil /s \"Singapore Standard Time\"",
    "exp": "No output means success."
   },
   {
    "s": "Make the domain controller authoritative (required on an isolated network).",
    "cmd": "w32tm /config /syncfromflags:NO /reliable:yes /update",
    "exp": "The command completed successfully."
   },
   {
    "s": "Point domain members at the domain hierarchy.",
    "cmd": "w32tm /config /syncfromflags:domhier /update",
    "exp": "The command completed successfully."
   },
   {
    "s": "Force a resync and confirm the source.",
    "cmd": "w32tm /resync /force & w32tm /query /status",
    "exp": "Source: <your-DC>.majorproject.local, with time within 5 minutes of the DC."
   }
  ],
  "check": {
   "cmd": "w32tm /query /status",
   "exp": "Source shows the domain hierarchy and clocks are within the five-minute Kerberos window."
  }
 },
 {
  "n": 8,
  "t": "Ubuntu Server Installation",
  "steps": [
   {
    "s": "Install Ubuntu Server 24.04 with a guided LVM layout on a 40 GB disk.",
    "cmd": "Installer → Storage → 'Use an entire disk' + 'Set up this disk as an LVM group'",
    "exp": "The installer summary lists an LVM volume group on the 40 GB disk."
   },
   {
    "s": "Confirm the LVM layout after first boot.",
    "cmd": "lsblk",
    "exp": "ubuntu--vg-ubuntu--lv listed under the 40G disk."
   },
   {
    "s": "Confirm OpenSSH is installed.",
    "cmd": "systemctl status ssh",
    "exp": "Active: active (running)"
   },
   {
    "s": "Confirm the SSH port is open.",
    "cmd": "ss -tlnp | grep :22",
    "exp": "LISTEN 0 128 0.0.0.0:22"
   }
  ],
  "check": {
   "cmd": "systemctl status ssh",
   "exp": "active (running), or a listening socket on port 22."
  }
 },
 {
  "n": 9,
  "t": "Static IP and SSH from the Jumphost",
  "steps": [
   {
    "s": "Edit the netplan configuration (a temporary 'ip addr add' will not survive reboot).",
    "cmd": "sudo nano /etc/netplan/50-cloud-init.yaml",
    "exp": "File contains addresses: [192.168.5.130/24], nameservers 192.168.5.2, search majorproject.local."
   },
   {
    "s": "Apply the configuration.",
    "cmd": "sudo netplan apply",
    "exp": "No output. Errors here are almost always YAML indentation (use spaces, never tabs)."
   },
   {
    "s": "Verify the address was assigned.",
    "cmd": "ip addr show ens33",
    "exp": "inet 192.168.5.130/24 brd 192.168.5.255 scope global ens33"
   },
   {
    "s": "Connect from the Jumphost.",
    "cmd": "ssh youruser@192.168.5.130",
    "exp": "Ubuntu login banner followed by a shell prompt."
   }
  ],
  "check": {
   "cmd": "ip addr show ens33",
   "exp": "inet 192.168.5.130/24 persists across a reboot."
  }
 },
 {
  "n": 10,
  "t": "Registering Linux in AD DNS",
  "steps": [
   {
    "s": "Confirm the A record resolves from the Linux node.",
    "cmd": "nslookup majorproject.local",
    "exp": "Name: majorproject.local\nAddress: 192.168.5.2"
   },
   {
    "s": "Confirm the DNS search suffix is applied.",
    "cmd": "resolvectl status",
    "exp": "DNS Servers: 192.168.5.2   DNS Domain: majorproject.local"
   },
   {
    "s": "Connect by hostname rather than IP address.",
    "cmd": "ssh youruser@linux-server",
    "exp": "The connection succeeds, proving name resolution via AD DNS."
   }
  ],
  "check": {
   "cmd": "nslookup linux-server.majorproject.local",
   "exp": "Address: 192.168.5.130"
  }
 },
 {
  "n": 11,
  "t": "Joining Linux to Active Directory with SSSD",
  "steps": [
   {
    "s": "Confirm the clocks agree — Kerberos rejects skew beyond five minutes.",
    "cmd": "date",
    "exp": "Within 5 minutes of the domain controller's clock."
   },
   {
    "s": "Confirm the domain is advertised in DNS (realm discovery depends on this).",
    "cmd": "nslookup -type=SRV _ldap._tcp.majorproject.local",
    "exp": "service = 0 100 389 <your-DC>.majorproject.local"
   },
   {
    "s": "Install the domain integration packages.",
    "cmd": "sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin krb5-user",
    "exp": "Kerberos prompts for the default realm — enter MAJORPROJECT.LOCAL in uppercase."
   },
   {
    "s": "Set the fully qualified hostname.",
    "cmd": "sudo hostnamectl set-hostname linux-server.majorproject.local",
    "exp": "No output; 'hostname -f' now returns the FQDN."
   },
   {
    "s": "Discover the domain before committing to the join.",
    "cmd": "realm discover majorproject.local",
    "exp": "type: kerberos\nserver-software: active-directory\nclient-software: sssd"
   },
   {
    "s": "Join the domain.",
    "cmd": "sudo realm join --user=Administrator majorproject.local",
    "exp": "Prompts for the password, then returns silently. Silence means success."
   },
   {
    "s": "Verify domain membership.",
    "cmd": "realm list",
    "exp": "configured: kerberos-member"
   },
   {
    "s": "Verify a domain identity maps to a POSIX user.",
    "cmd": "id Administrator@majorproject.local",
    "exp": "uid=13400500(administrator@majorproject.local) plus domain group memberships."
   },
   {
    "s": "Allow short usernames and auto-create home directories.",
    "cmd": "sudo systemctl restart sssd && sudo pam-auth-update --enable mkhomedir",
    "exp": "No errors; SSSD restarts cleanly."
   },
   {
    "s": "Log in from the Jumphost with domain credentials.",
    "cmd": "ssh Administrator@linux-server",
    "exp": "Authenticates with the AD password and lands in a newly created home directory."
   }
  ],
  "check": {
   "cmd": "ssh Administrator@linux-server",
   "exp": "Login succeeds using Active Directory credentials — cross-platform identity is working."
  }
 }
];

(function(){
 const host=document.getElementById('eitalf-portal');if(!host)return;
 const KEY='eitalf-progress';let state={};
 try{state=JSON.parse(localStorage.getItem(KEY))||{}}catch(e){state={}}

 const top=document.createElement('div');
 top.innerHTML='<div style="display:flex;justify-content:space-between;align-items:baseline">'
   +'<span style="font-weight:600">Overall progress</span>'
   +'<span id="portal-pct" style="font-size:1.4rem;font-weight:700">0%</span></div>'
   +'<div class="portal-bar-wrap"><div id="portal-bar"></div></div>';
 host.appendChild(top);

 function save(){try{localStorage.setItem(KEY,JSON.stringify(state))}catch(e){}}

 function refresh(){
   let d=0,tot=0;
   EITALF_LABS.forEach(l=>l.steps.forEach((_,i)=>{tot++;if(state[l.n+'-'+i])d++}));
   const p=tot?Math.round(d/tot*100):0;
   document.getElementById('portal-pct').textContent=p+'%';
   document.getElementById('portal-bar').style.width=p+'%';
   EITALF_LABS.forEach(l=>{
     const el=document.getElementById('done-'+l.n);
     if(el){const c=l.steps.filter((_,i)=>state[l.n+'-'+i]).length;
       el.textContent=c+'/'+l.steps.length;}
   });
   save();
 }

 function esc(s){return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');}

 EITALF_LABS.forEach(l=>{
  const card=document.createElement('div');card.className='lab-card';
  const head=document.createElement('button');head.className='lab-head';
  head.type='button';head.setAttribute('aria-expanded','false');
  head.innerHTML='<span class="lab-badge">'+l.n+'</span>'
    +'<span class="lab-title"><span style="font-size:.75rem;opacity:.6;display:block">Lab '+l.n+'</span><strong>'+esc(l.t)+'</strong></span>'
    +'<span class="lab-done" id="done-'+l.n+'">0/'+l.steps.length+'</span>'
    +'<span style="opacity:.5">&#9662;</span>';

  const body=document.createElement('div');body.className='lab-body';
  const inner=document.createElement('div');inner.className='lab-inner';

  l.steps.forEach((st,i)=>{
    const id=l.n+'-'+i;
    const row=document.createElement('label');row.className='lab-step';
    const cb=document.createElement('input');cb.type='checkbox';cb.checked=!!state[id];
    const bodyDiv=document.createElement('div');bodyDiv.className='step-body';
    bodyDiv.style.opacity=cb.checked?.55:1;

    const txt=document.createElement('span');txt.className='step-text';txt.textContent=st.s;
    bodyDiv.appendChild(txt);

    if(st.cmd){const c=document.createElement('code');c.className='step-cmd';c.textContent=st.cmd;bodyDiv.appendChild(c);}
    if(st.exp){const e=document.createElement('span');e.className='step-exp';
      e.innerHTML='<b>Expected:</b> '+esc(st.exp).replace(/\n/g,'<br>');
      bodyDiv.appendChild(e);}

    cb.onchange=()=>{state[id]=cb.checked;bodyDiv.style.opacity=cb.checked?.55:1;refresh()};
    row.appendChild(cb);row.appendChild(bodyDiv);inner.appendChild(row);
  });

  const chk=document.createElement('div');chk.className='lab-check';
  chk.innerHTML='<strong>&#10003; Final verification:</strong> <code>'+esc(l.check.cmd)+'</code>'
    +'<br><span style="opacity:.75">Expected: '+esc(l.check.exp)+'</span>';
  inner.appendChild(chk);

  body.appendChild(inner);card.appendChild(head);card.appendChild(body);host.appendChild(card);

  head.onclick=()=>{
    const open=body.style.maxHeight&&body.style.maxHeight!=='0px';
    body.style.maxHeight=open?'0':inner.scrollHeight+40+'px';
    head.setAttribute('aria-expanded',open?'false':'true');
  };
 });

 const reset=document.createElement('button');
 reset.className='portal-reset';reset.type='button';reset.textContent='Reset all progress';
 reset.onclick=()=>{if(confirm('Clear all saved progress?')){state={};
   host.querySelectorAll('input[type=checkbox]').forEach(c=>{c.checked=false;
     const b=c.parentElement.querySelector('.step-body');if(b)b.style.opacity=1;});
   refresh();}};
 host.appendChild(reset);

 refresh();
})();
</script>
