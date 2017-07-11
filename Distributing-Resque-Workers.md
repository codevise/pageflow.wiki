Pageflow supports running Resque workers on multiple hosts. This can help to reduce the load on the host running the web server. Since uploaded files are processed in Resque jobs, you need to make sure that files inside the `Pageflow.config.paperclip_filesystem_root` directory are available on the Resque worker's host. 

You can use one of the following options to synchronize files between hosts:

* [Amazon Elastic File System](https://aws.amazon.com/de/efs/) if you are running on EC2
* A custom NFS setup

Ensure Pageflow places files in the synchronized directory:

```ruby
# config/initializers/pageflow.rb
config.paperclip_filesystem_root = '/mnt/share'
```

Worker jobs will automatically retry file processing if a file has not yet been synchronized to the host. Distribution of file processing jobs across multiple worker hosts is handled by Resque automatically.  

