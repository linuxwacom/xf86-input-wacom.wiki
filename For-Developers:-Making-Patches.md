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


## Signing off your patch ##
A ''Signed-off-by:'' tag in your commit message certifies that you wrote it or
otherwise have the right to pass it on as a open-source patch. 

If your patch fixes a bug, include the hash and patch title of the patch you are fixing
in your commit message. Also include a link to any relevant bug reports. Finally, if this
is Linux kernel patch that fixes a bug, cc stable with the earliest version of the kernel
that contains this bug. 

Example Signed-off-by section:
<pre>
Signed-off-by: Ada Lovelace &lt;ada@example.com&gt;
Fixes: c7f0522a1ad1 ("HID: wacom: add Intuos 42 support")
Link: https://github.com/linuxwacom/input-wacom/issues/4243
Cc: &lt;stable@vger.kernel.org&gt; # v4.5+

</pre>

For more information on signing-off your patch, and making patches in general, see the [kernel guidelines](https://www.kernel.org/doc/html/v4.12/process/submitting-patches.html).
