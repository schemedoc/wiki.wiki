## AsciiDoc

### Larceny

    proc:compile-file[args="sourcefile",optarg="slfaslfile"]
    
    Compiles _sourcefile_, which must be a string naming
    a file that contains source code for one or more
    R7RS/R6RS libraries or a top-level program.
    If _slfaslfile_ is supplied as a second argument,
    then it must be a string naming the file that will
    contain the compiled code; otherwise the name of
    the compiled file is obtained from _sourcefile_
    by replacing the "`.sld`" or "`.sls`" suffix with "`.slfasl`".

### SigScheme

    SRFI-60 Integer as Bits
    ~~~~~~~~~~~~~~~~~~~~~~~
    
    Only following procedures are implemented.
    
      - Bitwise Operations
        * *procedure:* logand n1 ...
        * *procedure:* bitwise-and n1 ...
        * *procedure:* logior n1 ...
        * *procedure:* bitwise-ior n1 ...
        * *procedure:* logxor n1 ...
        * *procedure:* bitwise-xor n1 ...
        * *procedure:* lognot n
        * *procedure:* bitwise-not n
        * *procedure:* bitwise-if mask n0 n1
        * *procedure:* bitwise-merge mask n0 n1
        * *procedure:* logtest j k
        * *procedure:* any-bits-set? j k

## Comments in C source code

### STklos

    /*
    <doc EXT hash-table-ref
     * (hash-table-ref hash key)
     * (hash-table-ref hash key thunk)
     *
     * Returns the value associated with |key| in the given |hash| table. If no
     * value has been associated with |key| in |hash|, the specified |thunk| is
     * called and its value is returned; otherwise an error is raised.
     * @lisp
     * (define h1 (make-hash-table))
     * (hash-table-set! h1 'foo (list 1 2 3))
     * (hash-table-ref  h1 'foo)                 =>  (1 2 3)
     * (hash-table-ref  h1 'bar
                           (lambda () 'absent))  =>  absent
     * (hash-table-ref  h1 'bar)                 =>  error
     * (hash-table-set! h1 '(a b c) 'present)
     * (hash-table-ref  h1 '(a b c)
                            (lambda () 'absent)) => absent
     *
     * (define h2 (make-hash-table equal?))
     * (hash-table-set! h2 '(a b c) 'present)
     * (hash-table-ref  h2 '(a b c))             => present
     * @end lisp
    doc>
    */

## Comments in Scheme source code

### Mosh

    #|
        Function: make-client-socket
  
        Returns a client socket connected to an Internet address.
  
        The Internet address is identified by node and service. make-client-socket uses getaddrinfo(3) to look up it.
  
        The arguments node, service, ai-family, ai-socktype, ai-flags, and ai-protocol will be passed to getaddrinfo(3) as a correspondent parameter.Refer to getaddrinfo(3) manual page for details
  
        Prototype:
        > (make-client-socket node service . options)
  
        Parameters:
  
          node - a network address. (examples: "www.w3.org", "localhost", "128.30.52.45")
          service - a network service. (examples: "http", "ssh", "80", "22")
          ai-family(optional) - an address family specifier. <AF_INET> (default), <AF_INET6> or <AF_UNSPEC>.
          ai-socktype(optional) - a socket type specifier. <SOCK_STREAM> (default) or <SOCK_DGRAM>.
          ai-flags - an additional options specifier. <AI_ADDRCONFIG>, <AI_ALL>, <AI_CANONNAME>, <AI_NUMERICHOST>, <AI_NUMERICSERV>, <AI_PASSIVE>, <AI_V4MAPPED> or 0(default).
          ai-protocol - a protocol specifier. <IPPROTO_TCP>, <IPPROTO_UDP>, <IPPROTO_RAW> or 0(default).
  
        Returns:
  
          client socket.
    |#

## DocBook XML

### RScheme

    {RefEntry}
    {RefNameDiv}
      {RefName}string-search{/RefName}
      {RefPurpose}Search a string{/RefPurpose}
      {RefClass role="Type"}function{/RefClass}
    {/RefNameDiv}
    {RefSynopsisDiv}
    {FuncSynopsis Role="Scheme"}
    {FuncPrototype}
    {FuncDef}{Function/string-search/{/FuncDef}
    {ParamDef role="arguments"}<!-- spaces are significant -->
     {Parameter/string/ {Parameter/item/{/ParamDef}{ParamDef role="returns"}
    {Parameter}index{/Parameter}{/ParamDef}{/FuncPrototype}
    {/FuncSynopsis}
    {RefSect2}
      {Title}Arguments{/Title}
      {VariableList}
       {VarListEntry}
        {Term}string{/Term}
        {ListItem}{para}
    An instance of {ClassName/<string>/.{/para}
        {/ListItem}
       {/VarListEntry}
       {VarListEntry}
        {Term}item{/Term}
        {ListItem}{para}
    An item for which to search, a {ClassName/<char>/ or {ClassName/<string>/.{/para}
        {/ListItem}
       {/VarListEntry}
       {VarListEntry}
        {Term}offset{/Term}
        {ListItem}{para}
    The offset in {Parameter}string{/Parameter} at which to start searching.  Defaults to 0.{/para}
        {/ListItem}
       {/VarListEntry}
      {/VariableList}
    {/RefSect2}
    {RefSect2}
      {Title}Return Values{/Title}
      {VariableList}
       {VarListEntry}
        {Term}index{/Term}
        {ListItem}{para}
    An instance of {ClassName/<fixnum>/ if found, otherwise {UserInput}#f{/UserInput}{/para}
        {/ListItem}
       {/VarListEntry}
      {/VariableList}
    {/RefSect2}
    {/RefSynopsisDiv}
    {RefSect1}
      {Title}Description{/Title}
    {para}
    This function searches the given {Parameter}string{/Parameter} for an
    occurrence of the {Parameter}item{/Parameter}, which may be a string or
    a character.{/para}
    {/RefSect1}
    {/RefEntry}

### SISC

    <para>
      <blockquote>
        <para>
          <indexterm><primary>define-values</primary>
          </indexterm>
          &syntax;
          <methodsynopsis language="scheme" id="definevalues">
            <type>undefined</type>
            <methodname>define-values</methodname>
            <methodparam>
              <parameter>(binding</parameter>
            </methodparam>
            <methodparam rep="repeat">
              <parameter>binding</parameter>
            </methodparam>
            <methodparam><parameter>)</parameter>
            </methodparam>
            <methodparam>
              <parameter>expression</parameter>
            </methodparam>
          </methodsynopsis>
          <blockquote>
            <para>
              Evaluates the expression in the body, which
              must return the same number of values as
              there are binding names.  Each value is then
              bound (in an undefined order) to each binding
              name.
            </para>
          </blockquote>
        </para>
      </blockquote>
    </para>

## HTML/XHTML

### LispMe

    <h2><a name="desc_quotient">quotient</a></h2>
    <tt>quotient</tt> divides two integers ignoring the remainder.<p>
    <table border>
    <tr> <td><b>Category</b></td>
         <td>Primitive procedure</td>
    <tr> <td><b>Format</b></td>
         <td><tt>(quotient <i>int<sub>1</sub> int<sub>2</sub></i>)</tt></td>
    <tr> <td><b>Parameters</b></td>
         <td> <table>
           <tr><td><tt><i>int<sub>1</sub></i></tt></td><td>an integer
           <tr><td><tt><i>int<sub>2</sub></i></tt></td><td>an integer
         </table> </td>
    <tr> <td><b>Description</b></td>
         <td><tt>quotient</tt> divides two integer numbers truncating
         the result to an integer. Division by zero is an
         <a href="lm_err.htm#err_div_by_zero">error</a>.</td>

### Ypsilon

    <tr>
      <td class="subject_td" nowrap>
        <span class="subject_identifier"><a href="#lookup-shared-object">lookup-shared-object</a></span>
      </td>
      <td class="subject_td">
        Returns an address corresponding to a symbol name in a shared object
      </td>
    </tr>
    <tr>
      <td>
        <span class="exports_identifier"><a href="http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_idx_442">complex?</a></span>
      </td>
      <td>
        <span class="exports_identifier">
          <a href="#rnrs">(rnrs)</a>
          <a href="#rnrs.base">(rnrs base)</a>
        </span>
      </td>
    </tr>

## Markdown

### Foment

    `(import (foment base))` to use these procedures.
    
    procedure: `(make-tracker)`<br>
    procedure: <tt>(_tracker_)</tt><br>
    procedure: <tt>(_tracker_ _obj_)</tt><br>
    procedure: <tt>(_tracker_ _obj_ _ret_)</tt>
    
    A new tracker will be returned. A tracker is a procedure which encapsulates a group of objects
    to be tracked for when the garbage collector moves them during a copying collection and a group
    of objects which have been moved. Initially, both groups of objects are empty.
    
    To add an object to the group of objects being tracked, call the tracker with the object as the
    only argument. Or call the tracker with the object to be tracked and an object to be returned
    when the tracked object moves.
    
        (define t (make-tracker))
        (define obj (cons 'a 'b))
        (define ret (cons (cons 'w 'x) (cons 'y 'z)))
        (t obj)
        (t (car ret) ret)

### Gerbil

    ### builtin-type-info
    ```
    (defclass (builtin-type-info generic-type-info) (runtime-identifier))
    ```

### Vonuvoli

    <a id='definition__r7rs__string_3d_3f'></a>
    
    # `string=?` -- `r7rs` Definition
    
    
    <a id='definition__r7rs__string_3d_3f__kind'></a>
    
    #### Kind
    
    `comparator`;
    
    
    <a id='definition__r7rs__string_3d_3f__procedure-signature'></a>
    
    #### Procedure signature
    
    Procedure variants:
     * `((string) -> (true))`
       * input: a value of type [`string`](../../r7rs/types/string.md#type__r7rs__string);
       * output: a value of type [`true`](../../r7rs/types/true.md#type__r7rs__true);
     * `((string ...) -> (boolean))`
       * inputs:
         * a value of type [`string`](../../r7rs/types/string.md#type__r7rs__string);
         * `...` (i.e. variadic);
       * output: a value of type [`boolean`](../../r7rs/types/boolean.md#type__r7rs__boolean);
    
    
    <a id='definition__r7rs__string_3d_3f__exports'></a>
    
    #### Exports
    
     * [`scheme:base`](../../r7rs/exports/scheme_3a_base.md#export__r7rs__scheme_3a_base) -- `(scheme base)`;

## Scribe/Scribble

### Sagittarius

    @define[Function]{@name{floor/} @args{n1 n2}}
    @define[Function]{@name{floor-quotient} @args{n1 n2}}
    @define[Function]{@name{floor-remainder} @args{n1 n2}}
    @define[Function]{@name{truncate/} @args{n1 n2}}
    @define[Function]{@name{truncate-quotient} @args{n1 n2}}
    @define[Function]{@name{truncate-remainder} @args{n1 n2}}
    @desc{These procedures implement number-theoretic (integer) division.
    It is an error if @var{n2} is zero.
    
    The procedure ending @code{/} returns two integers; the other procedures
    return an integer. All the procedures compute a quotient @var{nq} and
    remainder @var{nr} such that @code{@var{n1} = @var{n2}*@var{nq} + @var{nr}}.
    for each of the division operators, there are three procedures defined as
    follows;

### scsh

    @defproc/nolink[(errno-error [errno integer?] [syscall string?] [data any/c] ...) any]{
    Raises a Unix error exception for Unix error number @var{errno}. The @var{syscall} and @var{data}
    arguments are packaged up in the exception packet passed to the exception handler.
    }
    
    @deftogether[(@defform/nolink[(with-errno-handler handler-spec ... body)]
                  @defproc/nolink[(with-errno-handler* [handler (-> integer? (listof any/c) (values any/c ...))]
                                                                  [thunk (-> (values any/c ...))])
                           (values any/c ...)])]{
    Unix syscalls raise error exceptions by calling @code{errno-error}. Programs can use
    @code{with-errno-handler*} to establish handlers for these exceptions.

## TeX/LaTeX

### Chez

    \entryheader
    \formdef{fxquotient}{\categoryprocedure}{(fxquotient \var{fixnum_1} \var{fixnum_2} \dots)}
    \returns see explanation
    \listlibraries
    \endentryheader
    
    \noindent
    \scheme{fxquotient} is identical to \scheme{fx/}.
    See the description of \scheme{fx/} above.

### Ikarus

    \idxlabeldefun{set-port-mode"!}{set-port-mode"!}{set-port-mode-bang}{set-port-mode!}{procedure}
    %\defun{set-port-mode!}{procedure}
    %\index{set-port-mode@\texttt{set-port-mode"!}}
    \texttt{(set-port-mode!\ ip mode)} 
    
    The \texttt{set-port-mode!} procedure modifies the lexical syntax
    accepted by subsequent calls to \texttt{read} on the input port.
    The mode is a symbol which should be one of \texttt{r6rs-mode} or
    \texttt{ikarus-mode}.  The effect of setting the port mode is
    similar to that of reading the \texttt{\#!r6rs} or \texttt{\#ikarus}
    from that port.

### Scheme48

    \begin{protos}
    \proto{process-id?}{ x}{boolean}
    \proto{process-id=?}{ process-id0 process-id1}{boolean}
    \proto{process-id->integer}{ process-id}{integer}
    \proto{integer->process-id}{ integer}{process-id}
    \end{protos}
    \noindent
    %A \cvar{process-id} is a  around the actual integer id.
    \code{Process-id?} is a predicate for process-ids,
    \code{process-id=?} compares two to see if they are the same,
     and \code{process-id-uid} returns the actual Unix id.
    \code{Process-id->integer} and \code{integer->process-id}
     convert process ids to and from integers.

## Texinfo

### Bigloo

    @deffn {procedure} quotient  n1 n2
    @deffnx {procedure} remainder  n1 n2
    @deffnx {procedure} modulo  n1 n2

    These procedures implement number-theoretic (integer)
    division.  @var{n2} should be non-zero.  All three procedures
    return integers.  If @var{n1}/@var{n2} is an integer:

    @smalllisp
        (quotient @var{n1} @var{n2})                   @result{} @var{n1}/@var{n2}
        (remainder @var{n1} @var{n2})                  @result{} 0
        (modulo @var{n1} @var{n2})                     @result{} 0
    @end smalllisp

### Gambit

    @deffn procedure compile-file @var{file} @r{[}@code{options:} @var{options}@r{]} @r{[}@code{output:} @var{output}@r{]} @r{[}@code{module-name:} @var{module-name}@r{]} @r{[}@code{linker-name:} @var{linker-name}@r{]} @r{[}@code{expression:} @var{expression}@r{]} @r{[}@code{cc-options:} @var{cc-options}@r{]} @r{[}@code{ld-options-prelude:} @var{ld-options-prelude}@r{]} @r{[}@code{ld-options:} @var{ld-options}@r{]}
    @pindex gsc
    @findex load
    @cindex object file
    
    The @var{file}, @var{options}, @var{output}, @var{module-name}, @var{linker-name}, and @var{expression} parameters have the
    same meaning as for the @code{compile-file-to-target} procedure, except that
    @var{file} may be a Scheme source file or a
    file possibly generated by the Gambit Scheme compiler (for example

### Gauche

    @deffn {Generic Function} make
    @deffnx {Method} make (class <class>) arg @dots{}
    @c EN
    Creates an instance of @var{class} and returns it.
    @var{Arg} @dots{} is typically a keyword-value list
    to initialize the instance.
    @c JP
    @var{class} のインスタンスを生成し、それを返します。@var{arg} @dots{} は
    典型的な場合には、そのインスタンスを初期化するためのキーワード値のリストです。
    @c COMMON
    @end deffn

### Guile

    @deffn {Scheme Procedure} procedure-property proc key
    @deffnx {C Function} scm_procedure_property (proc, key)
    Return the property of @var{proc} with name @var{key}.
    @end deffn

### Kawa

    @deffn Procedure domterm-load-stylesheet stylesheet [name]
    The string @var{stylesheet} should be a literal CSS stylesheet
    which is downloaded into the current DomTerm console.
    The new stylesheet is given the attribute @code{name=@var{name}},
    where @var{name} defaults to @code{"Kawa"}.  If there is an
    existing stylesheey whose @code{name} attribute is @var{name},
    it is replaced.
    In this example we change the background color to light gray:
    @example
    (domterm-load-stylesheet "div.domterm @{ background-color: lightgray@}")
    @end example
    @end deffn

### MIT Scheme

    @deffn procedure simple-command-line-parser keyword thunk [help]
    Defines @var{keyword} to be a simple command-line option.  When this
    keyword is seen on the command line, it causes @var{thunk} to be
    executed.  @var{Help}, when provided, should be a string describing
    the option in the @command{--help} output.
    @end deffn

### SCM

    @deffn {procedure} wait-for-input x
    @deffnx {procedure} wait-for-input x port1 @dots{}
    Returns a list those ports @var{port1} @dots{} which are @code{char-ready?}.
    @findex char-ready?
    If none of @var{port1} @dots{} become @code{char-ready?} within the time
    interval of @var{x} seconds, then #f is returned.  The
    @var{port1} @dots{} arguments may be omitted, in which case they default
    to the list of the value returned by @code{current-input-port}.
    @findex current-input-port
    @end deffn

## Troff

### Elk

    .[[
    .Pr regexp-match-start match number
    .Pr regexp-match-end match number
    .]]
    .LP
    These primitives return the start offset (or end offset, respectively)
    of the substring denoted by the integer \f2number\fP.
    A \f2number\fP argument of zero refers to the substring corresponding to
    the entire pattern.
    The offsets returned by these primitives can be directly used as
    arguments to the
    .Ix "substring primitive"
    \f2\%substring\fP primitive of Elk.

### STk

    .SH "IMAGE PROCEDURE"
    .PP
    When a bitmap image is created, Tk also creates a new procedure
    whose name is the same as the image.
    This procedure may be used to invoke various operations
    on the image.
    It has the following general form:
    .CS
    (\fIimageName option \fR?\fIarg arg ...\fR?)
    .CE
    \fIOption\fR and the \fIarg\fRs
    determine the exact behavior of the procedure.  The following
    procedures are possible for bitmap images:
    .TP
    (\fIimageName \fBcget\fR \fIoption\fR)
    Returns the current value of the configuration option given
    by \fIoption\fR.
    \fIOption\fR may have any of the values accepted by the
    \fBimage create bitmap\fR procedure.
    .TP
    (\fIimageName \fBconfigure\fR ?\fIoption\fR? ?\fIvalue option value ...\fR?)
    Query or modify the configuration options for the image.
    If no \fIoption\fR is specified, returns a list describing all of
    the available options for \fIimageName\fR (see \fBTk_ConfigureInfo\fR for
    information on the format of this list).  If \fIoption\fR is specified
    with no \fIvalue\fR, then the procedure returns a list describing the
    one named option (this list will be identical to the corresponding
    sublist of the value returned if no \fIoption\fR is specified).  If
    one or more \fIoption\-value\fR pairs are specified, then the procedure
    modifies the given option(s) to have the given value(s);  in
    this case the procedure returns an empty string.
    \fIOption\fR may have any of the values accepted by the
    \fBimage create bitmap\fR procedure.

## Wikitext

### Chicken

     [procedure] (compile-file FILENAME #!key options output-file)
    
    Compiles the Scheme source file {{FILENAME}} into a dynamically
    loadable library by invoking the {{csc}} compiler driver. If the
    library can be successfully created, it is loaded into the current
    Scheme process. {{options}} may be a list of strings which are passed
    as additional command line options to {{csc}}.