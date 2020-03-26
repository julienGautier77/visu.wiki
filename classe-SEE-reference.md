# class SEE 
## SEE (file=None,  path=None, confpath=None, confMot=None, name='VISU', **kwds)
file = name of the file to open  
        path=path of the file to open   
        confpath=path   of  the ini file  
        file name of the ini file if =None ini file will be the one in visu folder  

        confMot usefull if RSAI motors is read  
        name= name of the item  in the ini file could be usfull if there is more than two visu widget open in the same   time  
        default is  VISU  
        kwds :
            "aff" = "right" or "left" display button on the  right or on the left
            "fft"="on" or "off" to display fft window  
            "encercled" ="on" or "off" to display encercled window  
            "meas"="on" or "off" to display measurement window

##  SEE.newDataReceived(self,data) 
display data when it is used  
