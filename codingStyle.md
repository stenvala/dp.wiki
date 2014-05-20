# Short style guide for programming

The structure of the file header until the function really starts **must** be of following type
<pre>
function [returnValues ...] = mFileName(parameter1, parameter2, varargin)
  % Summary of the method.
  %
  % Description of the method. (if applicable)
  %
  % parameters:
  %  - parameter name {default value}: description
  %
  % varargin:
  %  - property {default value}: description
  %
  % Created: Name (e-mail)
  % Contributed: Name (e-mail)
  % Contributed: Name (e-mail)
  % ...
  %

end
</pre>

List parameters in the order of appearance. Don't use default parameters if you use `varargin`. Also, if you use `varargin`, don't use `nargin` to test number of arguments. Thus, the example fails from this part.

List `varargin` (Variable-length input argument list) `(property,value)`-pairs in alphabetical order.

If the function is a method of a class, then the first parameter is always named `this`. Explain constructor parameters in the class header.

In `varargin` optional `(property,value)`-pairs are given in Matlab style like
<pre>
plot(x,y,'linewidth',2)
</pre>

In `m-file` optional parameters are loaded as
<pre>
% first set default values
defaults.valueA = 1;
params = setDefaultParameters(defaults,varargin);
</pre>

Then, it is easy to use these as `params.valueA`.

Always end function with `end`, though it is not necessary in Matlab.

Use following indent size 2 and Function indenting format _Indent all functions_.

Naming conventions should be quite obvious.

