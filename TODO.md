- Do the actual DFS implementation backed by minio and mysql
  - commit pack implementation
    - So this is kind of Done, but not in a way that can handle concurrency right. There are a few things that matter to a proper handling of this piece of code.
      1. Each push consists of 2 parts, the objects and the refs
      2. These two parts are "comitted" to their data-stores separately, even if these data stores are the same object store
      3. The first part must handle concurrency, you can get 2 pushes coming in at the same time, but that does not mean that they will conflict, think people pushing different branches at the same time
      4. Actual pack file list update takes fractions of a second, even if the push took minutes, so the window for an actual conflict is quite narrow
      5. Once pack file list was updated with RECEIVE packs, the next Object Store commitImpl will handle refs, when using object store backed ref table old refs are read, the last ID (Max update index) is retrieved, and a new pack with the next id is created, this way if two ref updates happen at the same time - pushes will conflict (I am not even sure my object store will revert received packs properly, or will have to wait for a GC) pushes will conflict even if they are for different branches from what I understand
    - Plan currently is to keep the code as is, as it works for a single-threaded case, and implement minio backing store first to close the feedback loop, then I can work on some kind of tests to validate how this works or fails, and rework the database code completely.
  - minio backed stream reader and writer
    - maybe an abstraction that handles a shared in-memory cache for blocks being written/retrieved
- Grpc Helpers
- Create Repository Grpc Command
- Implement RepositoryCache implementation for DFS repositories
  - guava?
- Add a CLI sub-command that uses GRPC interface
  - java -jar nukagit.jar manage create_user and so on, or maybe a separate jar in a sub-project
- Figure out access controls
  - create user call with key upload and storage in the database
  - reconfigure ssh server when keys are added/removed
  - figure out how to use all the keys to different users even though they are for the same username (can I find out which key was used to authenticate a session??)
  - develop a simple access model based on ordered ref/branch matchers
    - extract all the refs being modified and types of modification (force push or not) for each ref
    - store rules in the database per repository
- Packer image builds
- Automated github Container builds and jar builds
- Terraform
  - for the most basic setup (single note minio, single node mysql, single node nukagit), this should get me to figure out secret management, packer images, minio configuration and any other things I find out along the way
  - for the 2 region setup, so proper networking to allow regions to see each other, geodns load balancer, minio and mysql replication strategies)