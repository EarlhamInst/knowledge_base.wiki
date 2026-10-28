For large data transfers (>0.5TB), EI advise using the Globus service provided by Research Computing ([RC documentation here](https://nbip-research-computing.atlassian.net/wiki/spaces/CIS/pages/906166292/Globus+Data+Transfer+and+Sharing)). This system uses "collections" to facilitate transferring files into and out of the NBI file systems; it provides authentication system to share access externally and a built-in error checking process to ensure file integrity.

## Step 1 Access the Globus service
Log in though https://www.globus.org/, using your "Norwich Biosciences Institues" SSO.

Search _Collections_ through the search bar in https://app.globus.org/collections; note the default search filters next to the search bar, which may exclude collection that you expect to see.

There are two types of collection relevant here: _Mapped Collection_ and _Guest Collection_. A _Mapped Collection_ is an end point containing, containing multiple smaller _Guest Collections_. It can be helpful to think of a _Mapped collection_ as analogous to a server, and _Guest collections_ as buckets on that server. The three most important _Mapped collections_ for us are:

* **EI HPC Data (NBI)** - this collection is mapped to the HPC storage; users can only access areas here that their EI normally user allow. You cannot create a guest collection here, but you can read and write from/to it. It is inside the NBI firewall and not directly exposed to the wider internet.
* **NBI HPC User Home Directories** - this collection is mapped to the your NBI user home directory. You cannot create a guest collection here, but you can read and write from/to it. It is inside the NBI firewall and not directly exposed to the wider internet.
* **NBI Personal Short-Term Transfer Points** - this collection is mapped to an NBI server outside (most of) the NBI firewall. You can create a guest collection here, and it acts as a staging area for sharing data with external sources.

## Step 2 Create a _Guest Collection_ on **NBI Personal Short-Term Transfer Points**
1. Going to https://app.globus.org/collections (a link is on the left hand side bar)
2. Searching for **NBI Personal Short-Term Transfer Points** (unclick the "recent tasks" filter if necessary)
3. Clicking the link to the collection should land you on the Overview page; this provides a brief list of metadata about any collection. Of particular interest here is the Authentication Timeout field ("30 days"); this is the access time limit for any guest collection under this mapped collection. If a collection is not accessed in this window, it will be automatically deleted (although the files in the collection may be retained).
4. If you click the "Collections" tab, you will be shown the current collections on **NBI Personal Short-Term Transfer Points**; again note the filters which may be automatically pruning this page.
5. Click "Add Guest collection"; this will take you to a page where you can provide details for a new collection which you will own. As the owner you can then control access permissions for any other globus user, allowing you to share files externally. An important note here - it is not possible to change access permissions on a file-by-file basis, only by directory. For this reason it is advised that any collection you create should be based in it's own directory rather than your user area on *NBI Personal Short-Term Transfer Points**.

![Image of "Directory" field, with sub-menu open showing "New Folder" option](https://github.com/EarlhamInst/knowledge_base/blob/main/images/globus_directory.png)

6. After creating your collection, you will be immediately shown the permissions page for this collection. Click "Add Permissions - Share With" to open a new page; here you can choose which directory you want to manage permissions for, who you want to grant acccess to, and what access that should be. Note the collection will no longer see the parent directories above the path you set in the previous point (like "/globus/personal-transfer-point/aylingm/"). When granting access to individuals, you can search by username or email and any viable user should appear. You can add permissions for users without a globus account using just their email, but they will be required to register to access the collection.

## Step 3 Transfer files to/from the HPC
With a guest collection created on **NBI Personal Short-Term Transfer Points**, you can now set up transfer requests to an from the **EI HPC Data (NBI)**

1. Click "File manager" on the left hand bar; in the "Collection" search bar search for select the guest collection you just created. You should be returned the "File manager", showing the contents of your collection.
2. If there is only one pane visible for you, bring up a second by selecting "Two panes" in the "Panels" option in the top right hand of the page.
3. In the collection search bar for the second page, search for **EI HPC Data (NBI)**. You should be returned the "File manager", showing the contents of the HPC storage.
4. Navigate to whichever files you would like to transfer. Note that although permissions can only be controlled in collections on a directory basis, transfers can be made on an individual file basis.
5. When a file/files/directory has been selected, start the transfer process by clicking the "Start" button above the file display. Note that there is a button beneath each collection's pane; the source and destination of any transfer is decided by the direction of the arrow in the Start button.
6. You can see the progress of a transfer by clicking "Activity" in the left hand bar.

 
