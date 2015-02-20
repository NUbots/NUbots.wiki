User specific Vagrant configuration is possible by adding a Vagrantfile to the `~/.vagrant.d` directory.
An example Vagrantfile is listed below.

    Vagrant.configure("2") do |config|
        config.vm.provider :virtualbox do |vb|
            vb.customize ["modifyvm", :id, "--ioapic","on"]
            vb.customize ["modifyvm", :id, "--acpi", "on"]
            vb.customize ["modifyvm", :id, "--pae", "on"]
            vb.customize ["modifyvm", :id, "--hwvirtex", "on"]
            vb.memory = 8192
            vb.cpus = 8
        end
    end

