SGE Setup and Running HGAp with StarCluster
==========================================

Please follow the instruction from StarCluster Webpage to install it::

    http://star.mit.edu/cluster/docs/latest/quickstart.html

Here is a StarCluster config file for using the hgap_example AMI
(current AMI id: ``ami-42d46e2b``) config file::

    $ cat ~/.starcluster/config

    [aws info]
    aws_access_key_id = your_key_id
    aws_secret_access_key = your_access_key
    aws_user_id = your_user_id

    [key starcluster]
    key_location = ~/.ec2/starcluster.rsa


    [cluster smallcluster]
    keyname = starcluster
    cluster_size = 4 

    cluster_user = sgeadmin
    cluster_shell = bash
    master_image_id = ami-42d46e2b
    master_instance_type = c1.xlarge
    node_image_id = ami-42d46e2b
    node_instance_type = c1.xlarge
    availability_zone = us-east-1c


    [global]
    default_template = smallcluster
    ENABLE_EXPERIMENTAL=True

You will have to put in the correct ``aws_access_key_id``, ``aws_secret_access_key``
and ``aws_user_id``. Please refere to Amazon EC2's instruction on how to get these
information and the RSA "key".

With the configuration file, you can start a cluster with 4 ``c1.xlarge`` nodes::

    $ starcluster start mycluster

Login the the head node::
    
    $ startcluster sshmaster mycluster


SGE Setup
======================================================

Once you log into the head node, re-configure the SGE parallel environment and queue::

    $ cd /home/sge_setup/
    $ bash sge_setup.sh

Here is the parallel environment setting used by HGAP.py to submit jobs::

    $ cat smp_pe.cfg
    pe_name            smp
    slots              99999
    user_lists         NONE
    xuser_lists        NONE
    start_proc_args    /bin/true
    stop_proc_args     /bin/true
    allocation_rule    $pe_slots
    control_slaves     FALSE
    job_is_first_task  TRUE
    urgency_slots      min
    accounting_summary FALSE

And, this is the updated queue configuration from the StarCluster's default::

    $ cat all.q.cfg 
    qname                 all.q
    hostlist              @allhosts
    seq_no                0
    load_thresholds       np_load_avg=1.75
    suspend_thresholds    NONE
    nsuspend              1
    suspend_interval      00:05:00
    priority              0
    min_cpu_interval      00:05:00
    processors            UNDEFINED
    qtype                 BATCH INTERACTIVE
    ckpt_list             NONE
    pe_list               make orte smp
    rerun                 FALSE
    slots                 8
    tmpdir                /tmp
    shell                 /bin/bash
    prolog                NONE
    epilog                NONE
    shell_start_mode      posix_compliant
    starter_method        NONE
    suspend_method        NONE
    resume_method         NONE
    terminate_method      NONE
    notify                00:00:60
    owner_list            NONE
    user_lists            NONE
    xuser_lists           NONE
    subordinate_list      NONE
    complex_values        NONE
    projects              NONE
    xprojects             NONE
    calendar              NONE
    initial_state         default
    s_rt                  INFINITY
    h_rt                  INFINITY
    s_cpu                 INFINITY
    h_cpu                 INFINITY
    s_fsize               INFINITY
    h_fsize               INFINITY
    s_data                INFINITY
    h_data                INFINITY
    s_stack               INFINITY
    h_stack               INFINITY
    s_core                INFINITY
    h_core                INFINITY
    s_rss                 INFINITY
    h_rss                 INFINITY
    s_vmem                INFINITY
    h_vmem                INFINITY

If you have your own SGE setup, you need to make sure the queue you use has
enough slot number per nodes and the ``smp`` parallel environment is included.


Running HGAp
====================================================
Once the SGE environment is set, here are the steps by example to generate
pre-assembled long reads of a BAC from single SMRT(R) Cell data::

    $ cd /home/HGAP_test/
    $ source /opt/HGAP/bin/activate
    $ HGAP.py HGAP_preassembly.cfg &

Since the data is already generated in the AMI image, the above command will
not do anything. If you want to regenerate the data, do::

    $ rm -rf all_norm.fa dist_map/
    $ HGAP.py HGAP_preassembly.cfg &

The ``HGAP.py`` will dump reads from the ``bas.h5`` file and submit SGE jobs to
do the initial mapping and pre-assembling step.

You can collect the final pre-assembled reads by::

    $ cat dist_map/pre_assembled_reads_*.fa > pre_assembled_reads.fa

The pre-assembled reads can be used by Celera Assembler or MIRA to generate
a draft assembly which can be used as the template reference to generate final
high quality assembly with Quiver for the final consensus step.

You can run the M. ruber pre-assembly by::

    $ cd /home/mruber_preassembly
    $ HGAP.py HGAP_preassembly.cfg &

It will take a while. You can modify the number of chunks setting in 
``HGAP_preassembly.cfg`` and add more nodes to the cluster to speed it up.

Once you are done, you can log out from the cluster head-node and terminate
the cluster so Amazon will not keep charging you::

    $ starcluster terminate mycluster


