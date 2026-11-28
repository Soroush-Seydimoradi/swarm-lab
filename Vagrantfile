Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"

  nodes = {
    "manager1" => "192.168.56.10",
    "worker1"  => "192.168.56.11",
    "worker2"  => "192.168.56.12"
  }

  nodes.each do |name, ip|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip

      node.vm.provider "virtualbox" do |vb|
        vb.name   = name
        vb.memory = 1024
        vb.cpus   = 1
      end

      node.vm.provision "shell", inline: <<-SHELL
        echo 'vagrant:vagrant' | chpasswd
        sed -i 's/^PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf
        systemctl restart ssh
      SHELL
    end
  end

  config.vm.define "control" do |ctl|
    ctl.vm.hostname = "control"
    ctl.vm.network "private_network", ip: "192.168.56.9"

    ctl.vm.provider "virtualbox" do |vb|
      vb.name   = "control"
      vb.memory = 1024
      vb.cpus   = 1
    end

    ctl.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y ansible sshpass
      export ANSIBLE_HOST_KEY_CHECKING=False
      cd /vagrant/ansible
      ansible-playbook -i inventory.ini site.yml
    SHELL
  end

end