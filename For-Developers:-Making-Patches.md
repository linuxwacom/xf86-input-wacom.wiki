A patchset that is suitable for merging has to meet a number of formal requirements:
* it must be a submitted as a Pull Request on Github
* each commit must be signed off
* each commit must have a single-line subject (less than 72 characters)
* each commit must have a meaningful commit message
* If applicable, the driver must pass [<code>make check</code>](https://github.com/linuxwacom/xf86-input-wacom/wiki/Test-Suite)

You can submit a Pull Request for review and merging if the patchset meets these requirements. Below is more information on each of these three points.


## Signing off your patch ##
A ''Signed-off-by:'' tag in your commit message certifies that you wrote it or
otherwise have the right to pass it on as a open-source patch. For more information on this tag see the [kernel guidelines](https://www.kernel.org/doc/html/v4.12/process/submitting-patches.html).


## Commit message format ##
The commit message format follows the following style:
<pre>
One line summary less than 72 characters
   (a single blank line)
A multi-line or multi-paragraph message describing the change in more 
detail and, most of all, describes your motivation for this patch.

If you want to, you can include compiler output or statistics here too.

</pre>

As always when coding, common sense is the most important rule and there are patches where a single line is enough or other rules apply.
The goal of a commit message is always to make others quickly aware of your motivation and what you did so they can review the code with this in mind.