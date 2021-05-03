# Console Errors

## Warning: validateDOMNesting(...): <div> cannot appear as a child of <p>.
      Row was wrapped with <p></p> tag react Row and Col was creating div under the <P> so replacing <p> with <Div> 

## Received `true` for a non-boolean attribute `fluid`.
   pass a string instead: fluid="true" 
## Warning: Received `false` for a non-boolean attribute `out
   out={value.toString()}.
##. AccordionCollapse
it without={condition && value}, pass out={condition ? value : undefined}
## Each child in a list should have a unique "key" prop,(Note:It is not general solution it just way it can be solve at various place by finding unique key
   At Composition :  replace <>. with <React.Fragment key={item.name}>
## Received `true` for a non-boolean attribute `button`.
    button="true"
## Invalid DOM property `maxlength`. Did you mean `maxLength`?
    minlength has changed to minLength, maxlength has changed to maxLength
## The prop `dataSize` is marked as required in `PaginationTotal`, but its value is `undefined`.(note: this error has been fixed at all list pages)
  const [totalSize, setTotalSize] = useState(0);



