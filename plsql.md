create or replace function ms_anadmr.proc_ipersona_v2 (tipdoc number,documento varchar2,appaterno varchar2,
                                          apmaterno varchar2,nombres varchar2,nombrecompleto varchar2) 

return number is
  
v_ipersona number;          
v_tipdoc number;
v_documento varchar2(50);    
v_appaterno varchar2(500);
v_apmaterno varchar2(500);
v_nombres varchar2(500);
v_nombrecompleto varchar2(500);  
v_doc_sin_letra varchar2(50);
v_case number;
v_tipval number;

v_appaterno1_dm varchar2(500);
v_appaterno2_dm varchar2(500);
v_apmaterno1_dm varchar2(500);
v_apmaterno2_dm varchar2(500);
v_nombre1_dm varchar2(500);
v_nombre2_dm varchar2(500);

begin
  
  v_tipdoc := trim(replace(regexp_replace(tipdoc,'[[:punct:]]',''),chr(13)));
  v_appaterno:= upper(ms_anacqa.no_acento(trim(replace(regexp_replace(appaterno,'[[:punct:][:digit:]]',''),chr(13)))));
  v_apmaterno:= upper(ms_anacqa.no_acento(trim(replace(regexp_replace(apmaterno,'[[:punct:][:digit:]]',''),chr(13)))));
  v_nombres:= upper(ms_anacqa.no_acento(trim(replace(regexp_replace(nombres,'[[:punct:][:digit:]]',''),chr(13)))));
  v_nombrecompleto:= upper(ms_anacqa.no_acento(trim(replace(regexp_replace(nombrecompleto,'[[:punct:][:digit:]]',''),chr(13)))));    

  -- VALIDAR DOCUMENTOS
  ---------------------
  begin
  
        if v_tipdoc not in (1,6) then
           
           v_documento := trim(regexp_replace(documento,'[[:space:][:cntrl:]]',''));
           v_tipval := 3;
           
        elsif v_tipdoc = 1 then
        
           v_documento := trim(regexp_replace(documento,'[[:space:][:cntrl:][:punct:]]',''));           
        
           select v_documento into v_doc_sin_letra from dual
           where  not regexp_like(v_documento,'[[:alpha:]]');
             
           if v_doc_sin_letra is not null then
           
             if length(v_documento) < 8 then 
            
                v_documento := lpad(v_documento,8,'0');
             
             elsif length(v_documento) = 8 then 
                
                v_documento := v_documento;
             
             elsif length(v_documento) = 11 and substr(v_documento,1,1) like '10%' then
             
                v_documento := substr(v_documento,3,8);   
             
             elsif length(v_documento) > 8 and to_number(substr(v_documento,1,(length(v_documento)-8))) = 0 then
            
                v_documento := substr(v_documento,(length(v_documento)-7),8);   
             
             else 
                 
                v_ipersona := null;        
                return(v_ipersona);  
                          
             end if;
           
             v_tipval := 1;
           
           else
           
             v_ipersona := null;        
             return(v_ipersona);
               
           end if;
        
        elsif v_tipdoc = 6 then
        
           v_documento := trim(regexp_replace(documento,'[[:space:][:cntrl:][:punct:]]',''));
        
           select v_documento into v_doc_sin_letra from dual
           where  not regexp_like(v_documento,'[[:alpha:]]');
             
           if v_doc_sin_letra is not null then
           
             if length(v_documento) = 11 and substr(v_documento,1,2) like '10%' then 
            
                v_documento := substr(v_documento,3,8);   
                v_tipval := 1;
             
             elsif length(v_documento) = 11 and substr(v_documento,1,2) like '20%' then 
            
                v_documento := v_documento;   
                v_tipval := 2;
             
             else 
                 
                v_ipersona := null;        
                return(v_ipersona); 
                      
             end if;
           
           else
           
             v_ipersona := null;        
             return(v_ipersona);
               
           end if;
        
        end if;
  
  end;
  
  -- ESTABLECER CASOS
  -------------------
  begin
  
    if v_documento is not null then
        
        if v_appaterno is null and
           v_apmaterno is null and
           v_nombres is null and
           v_nombrecompleto is null then v_case := 0;
        
        elsif v_appaterno is not null and
              v_apmaterno is null and
              v_nombres is null and
              v_nombrecompleto is null then v_case := 1;
        
        elsif v_appaterno is not null and
              v_apmaterno is not null and
              v_nombres is null and
              v_nombrecompleto is null then v_case := 2;
        
        elsif (v_appaterno is not null and v_apmaterno is not null and v_nombres is not null) or
              v_nombrecompleto is not null then 
              
              if v_nombrecompleto is not null then v_nombrecompleto := v_nombrecompleto;
              else v_nombrecompleto := v_appaterno||' '||v_apmaterno||' '||v_nombres;
              end if;
              
              v_case := 3;
        
        elsif v_appaterno is not null and
              v_apmaterno is null and
              v_nombres is not null and
              v_nombrecompleto is null then v_case := 4;
        
        elsif v_appaterno is null and
              v_apmaterno is not null and
              v_nombres is null and
              v_nombrecompleto is null then v_case := 5;
        
        elsif v_appaterno is null and
              v_apmaterno is not null and
              v_nombres is not null and
              v_nombrecompleto is null then v_case := 6;
              
        elsif v_appaterno is null and
              v_apmaterno is null and
              v_nombres is not null and
              v_nombrecompleto is null then v_case := 7;
              
        end if;
    
        -- BUSCAR I_PERSONA
        -------------------
        begin
        
              if v_tipval = 1 then

                 if v_case = 0 then 
                       
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento;
                              
                    return(v_ipersona);        
                               
                 elsif v_case = 1 then 
                          
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento
                    and    (
                           a.x_appaterno = v_appaterno or
                           instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                           system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                           );

                    return(v_ipersona);        

                 elsif v_case = 2 then 
                        
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento
                    and    (
                                (
                                a.x_appaterno = v_appaterno or
                                instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                                system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                                )
                                and
                                (
                                a.x_apmaterno = v_apmaterno or
                                instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                                system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno)
                                )     
                           );
                                 
                    return(v_ipersona);

                 elsif v_case = 3 then              
                          
                    select case 
                           when length(trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))) > 3 
                           then trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))
                           end a,
                           case 
                           when length(trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))) > 3
                           then trim(substr(a.x_apmaterno,instr(a.x_apmaterno,' ')))
                           else a.x_apmaterno
                           end b,
                           case 
                           when length(trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))) > 3 
                           then trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))
                           end c,
                           case 
                           when length(trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))) > 3
                           then trim(substr(a.x_appaterno,instr(a.x_appaterno,' ')))
                           else a.x_appaterno
                           end d ,
                           trim(substr(a.x_nombre,1,instr(a.x_nombre,' '))) e,
                           trim(substr(a.x_nombre,instr(a.x_nombre,' '))) f
                           into
                           v_apmaterno1_dm,
                           v_apmaterno2_dm,
                           v_appaterno1_dm,
                           v_appaterno2_dm,
                           v_nombre1_dm,
                           v_nombre2_dm
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento;   
                    
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento
                    and    (
                               (
                               a.x_nombrestd = system.fonetico(v_nombrecompleto) or
                               instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(a.x_nombrecompleto,'[[:space:]]','')) > 0
                               ) or                               
                               (
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_appaterno1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_appaterno1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_appaterno2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_appaterno2_dm)>0)
                               ) and
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_apmaterno1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_apmaterno1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_apmaterno2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_apmaterno2_dm)>0)
                               ) and
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_nombre1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_nombre1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_nombre2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_nombre2_dm)>0)
                               )                                
                               ) or
                               (
                               instr(a.x_nombrecompleto,v_appaterno)>0 and
                               instr(a.x_nombrecompleto,v_apmaterno)>0 and
                               instr(a.x_nombrecompleto,v_nombres)>0                              
                               ) or
                               (
                                 (
                                 system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno) or
                                 instr(v_appaterno,substr(a.x_appaterno,1,4))>0
                                 ) and
                                 (
                                 system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno) or
                                 instr(v_apmaterno,substr(a.x_apmaterno,1,4))>0
                                 ) and
                                 (
                                 system.fonetico(a.x_nombre) = system.fonetico(v_nombres) or
                                 instr(v_nombres,substr(a.x_nombre,1,4))>0
                                 )  
                               )
                           );

                    return(v_ipersona);       
                          
                 elsif v_case = 4 then         
                          
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento
                    and    (
                                (
                                a.x_appaterno = v_appaterno or
                                instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                                system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                                )
                                and
                                (
                                a.x_nombre = v_nombres or
                                instr(v_nombres,substr(a.x_nombre,1,3))>0 or 
                                system.fonetico(a.x_nombre) = system.fonetico(v_nombres)
                                )         
                           );                         

                    return(v_ipersona);
                                  
                 elsif v_case = 5 then        

                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento
                    and    (
                           a.x_apmaterno=v_apmaterno or
                           instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                           system.fonetico(a.x_apmaterno)=system.fonetico(v_apmaterno)
                           );

                    return(v_ipersona);
                       
                 elsif v_case = 6 then 
                       
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento
                    and    (
                                (
                                a.x_apmaterno = v_apmaterno or
                                instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                                system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno)
                                )
                                and
                                (
                                a.x_nombre = v_nombres or
                                instr(v_nombres,substr(a.x_nombre,1,3))>0 or 
                                system.fonetico(a.x_nombre) = system.fonetico(v_nombres)
                                )         
                           );                         

                    return(v_ipersona);
                                  
                 elsif v_case = 7 then       
                          
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = 1
                    and    a.n_docprincipal = v_documento
                    and    (
                           a.x_nombre = v_nombres or
                           instr(v_nombres, substr(a.x_nombre,1,3))>0 or 
                           system.fonetico(a.x_nombre) = system.fonetico(v_nombres)    
                           );  
                                 
                    return(v_ipersona);
                          
                 end if;
                    
              end if;
                    
              if v_tipval = 2 then
                
                select b.i_persona into v_ipersona 
                from   ms_dmpersonas.d_personajuridica b
                where  b.n_ruc = v_documento;
                              
                return(v_ipersona);
                    
              end if;
                    
              if v_tipval = 3 then
                 
                 if v_case = 0 then 
                       
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento;
                              
                    return(v_ipersona);        
                               
                 elsif v_case = 1 then 
                          
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento
                    and    (
                           a.x_appaterno = v_appaterno or
                           instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                           system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                           );

                    return(v_ipersona);        

                 elsif v_case = 2 then 
                        
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento
                    and    (
                                (
                                a.x_appaterno = v_appaterno or
                                instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                                system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                                )
                                and
                                (
                                a.x_apmaterno = v_apmaterno or
                                instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                                system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno)
                                )     
                           );
                                 
                    return(v_ipersona);

                 elsif v_case = 3 then              
                          
                    select case 
                           when length(trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))) > 3 
                           then trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))
                           end a,
                           case 
                           when length(trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))) > 3
                           then trim(substr(a.x_apmaterno,instr(a.x_apmaterno,' ')))
                           else a.x_apmaterno
                           end b,
                           case 
                           when length(trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))) > 3 
                           then trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))
                           end c,
                           case 
                           when length(trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))) > 3
                           then trim(substr(a.x_appaterno,instr(a.x_appaterno,' ')))
                           else a.x_appaterno
                           end d ,
                           trim(substr(a.x_nombre,1,instr(a.x_nombre,' '))) e,
                           trim(substr(a.x_nombre,instr(a.x_nombre,' '))) f
                           into
                           v_apmaterno1_dm,
                           v_apmaterno2_dm,
                           v_appaterno1_dm,
                           v_appaterno2_dm,
                           v_nombre1_dm,
                           v_nombre2_dm
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento;   
                    
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento
                    and    (
                               (
                               a.x_nombrestd = system.fonetico(v_nombrecompleto) or
                               instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(a.x_nombrecompleto,'[[:space:]]','')) > 0
                               ) or                               
                               (
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_appaterno1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_appaterno1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_appaterno2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_appaterno2_dm)>0)
                               ) and
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_apmaterno1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_apmaterno1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_apmaterno2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_apmaterno2_dm)>0)
                               ) and
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_nombre1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_nombre1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_nombre2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_nombre2_dm)>0)
                               )                                
                               ) or
                               (
                               instr(a.x_nombrecompleto,v_appaterno)>0 and
                               instr(a.x_nombrecompleto,v_apmaterno)>0 and
                               instr(a.x_nombrecompleto,v_nombres)>0                              
                               ) or
                               (
                                 (
                                 system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno) or
                                 instr(v_appaterno,substr(a.x_appaterno,1,4))>0
                                 ) and
                                 (
                                 system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno) or
                                 instr(v_apmaterno,substr(a.x_apmaterno,1,4))>0
                                 ) and
                                 (
                                 system.fonetico(a.x_nombre) = system.fonetico(v_nombres) or
                                 instr(v_nombres,substr(a.x_nombre,1,4))>0
                                 )  
                               )
                           );

                    return(v_ipersona);       
                          
                 elsif v_case = 4 then         
                          
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento
                    and    (
                                (
                                a.x_appaterno = v_appaterno or
                                instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                                system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                                )
                                and
                                (
                                a.x_nombre = v_nombres or
                                instr(v_nombres,substr(a.x_nombre,1,3))>0 or 
                                system.fonetico(a.x_nombre) = system.fonetico(v_nombres)
                                )         
                           );                         

                    return(v_ipersona);
                                  
                 elsif v_case = 5 then        

                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento
                    and    (
                           a.x_apmaterno=v_apmaterno or
                           instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                           system.fonetico(a.x_apmaterno)=system.fonetico(v_apmaterno)
                           );

                    return(v_ipersona);
                       
                 elsif v_case = 6 then 
                       
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento
                    and    (
                                (
                                a.x_apmaterno = v_apmaterno or
                                instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                                system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno)
                                )
                                and
                                (
                                a.x_nombre = v_nombres or
                                instr(v_nombres,substr(a.x_nombre,1,3))>0 or 
                                system.fonetico(a.x_nombre) = system.fonetico(v_nombres)
                                )         
                           );                         

                    return(v_ipersona);
                                  
                 elsif v_case = 7 then       
                          
                    select a.i_persona into v_ipersona 
                    from   ms_dmpersonas.d_personanatural a
                    where  a.i_tipodocprincipal = v_tipdoc
                    and    a.n_docprincipal = v_documento
                    and    (
                           a.x_nombre = v_nombres or
                           instr(v_nombres, substr(a.x_nombre,1,3))>0 or 
                           system.fonetico(a.x_nombre) = system.fonetico(v_nombres)    
                           );  
                                 
                    return(v_ipersona);
                          
                 end if;                  
                 
                 if v_ipersona is null then
                     
                     if v_case = 0 then 

                        select b.i_persona into v_ipersona 
                        from   ms_dmpersonas.f_documentos_relacionados b
                        where  b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc;
                                  
                        return(v_ipersona);
                           
                     elsif v_case = 1 then 
                               
                        select a.i_persona into v_ipersona 
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc
                        and    (
                               a.x_appaterno = v_appaterno or
                               instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                               system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                               );

                        return(v_ipersona);

                     elsif v_case = 2 then 
                            
                        select a.i_persona into v_ipersona 
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc
                        and    (
                                    (
                                    a.x_appaterno = v_appaterno or
                                    instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                                    system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                                    )
                                    and
                                    (
                                    a.x_apmaterno = v_apmaterno or
                                    instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                                    system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno)
                                    )     
                               );
                                     
                        return(v_ipersona);

                     elsif v_case = 3 then 
                        
                        select case 
                               when length(trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))) > 3 
                               then trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))
                               end a,
                               case 
                               when length(trim(substr(a.x_apmaterno,1,instr(a.x_apmaterno,' ')))) > 3
                               then trim(substr(a.x_apmaterno,instr(a.x_apmaterno,' ')))
                               else a.x_apmaterno
                               end b,
                               case 
                               when length(trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))) > 3 
                               then trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))
                               end c,
                               case 
                               when length(trim(substr(a.x_appaterno,1,instr(a.x_appaterno,' ')))) > 3
                               then trim(substr(a.x_appaterno,instr(a.x_appaterno,' ')))
                               else a.x_appaterno
                               end d ,
                               trim(substr(a.x_nombre,1,instr(a.x_nombre,' '))) e,
                               trim(substr(a.x_nombre,instr(a.x_nombre,' '))) f
                               into
                               v_apmaterno1_dm,
                               v_apmaterno2_dm,
                               v_appaterno1_dm,
                               v_appaterno2_dm,
                               v_nombre1_dm,
                               v_nombre2_dm
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc;      
                     
                        select a.i_persona into v_ipersona 
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc
                        and    (
                               (
                               a.x_nombrestd = system.fonetico(v_nombrecompleto) or
                               instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(a.x_nombrecompleto,'[[:space:]]','')) > 0
                               ) or                               
                               (
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_appaterno1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_appaterno1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_appaterno2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_appaterno2_dm)>0)
                               ) and
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_apmaterno1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_apmaterno1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_apmaterno2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_apmaterno2_dm)>0)
                               ) and
                               (
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_nombre1_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_nombre1_dm)>0) or 
                               (instr(regexp_replace(v_nombrecompleto,'[[:space:]]',''),regexp_replace(v_nombre2_dm,'[[:space:]]',''))>0 or instr(v_nombrecompleto,v_nombre2_dm)>0)
                               )                                
                               ) or
                               (
                               instr(a.x_nombrecompleto,v_appaterno)>0 and
                               instr(a.x_nombrecompleto,v_apmaterno)>0 and
                               instr(a.x_nombrecompleto,v_nombres)>0                              
                               ) or
                               (
                                 (
                                 system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno) or
                                 instr(v_appaterno,substr(a.x_appaterno,1,4))>0
                                 ) and
                                 (
                                 system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno) or
                                 instr(v_apmaterno,substr(a.x_apmaterno,1,4))>0
                                 ) and
                                 (
                                 system.fonetico(a.x_nombre) = system.fonetico(v_nombres) or
                                 instr(v_nombres,substr(a.x_nombre,1,4))>0
                                 )  
                               )
                           );

                        return(v_ipersona);
                           
                     elsif v_case = 4 then 
                              
                        select a.i_persona into v_ipersona 
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc
                        and    (
                                    (
                                    a.x_appaterno = v_appaterno or
                                    instr(v_appaterno,substr(a.x_appaterno,1,3))>0 or 
                                    system.fonetico(a.x_appaterno) = system.fonetico(v_appaterno)
                                    )
                                    and
                                    (
                                    a.x_nombre = v_nombres or
                                    instr(v_nombres,substr(a.x_nombre,1,3))>0 or 
                                    system.fonetico(a.x_nombre) = system.fonetico(v_nombres)
                                    )         
                               );                         

                        return(v_ipersona);
                              
                     elsif v_case = 5 then        

                        select a.i_persona into v_ipersona 
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc
                        and    (
                               a.x_apmaterno=v_apmaterno or
                               instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                               system.fonetico(a.x_apmaterno)=system.fonetico(v_apmaterno)
                               );

                        return(v_ipersona);
                           
                     elsif v_case = 6 then 
                              
                        select a.i_persona into v_ipersona 
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc
                        and    (
                                    (
                                    a.x_apmaterno = v_apmaterno or
                                    instr(v_apmaterno,substr(a.x_apmaterno,1,3))>0 or 
                                    system.fonetico(a.x_apmaterno) = system.fonetico(v_apmaterno)
                                    )
                                    and
                                    (
                                    a.x_nombre = v_nombres or
                                    instr(v_nombres,substr(a.x_nombre,1,3))>0 or 
                                    system.fonetico(a.x_nombre) = system.fonetico(v_nombres)
                                    )         
                               );                         

                        return(v_ipersona);
                              
                     elsif v_case = 7 then
                             
                        select a.i_persona into v_ipersona 
                        from   ms_dmpersonas.d_personanatural a,
                               ms_dmpersonas.f_documentos_relacionados b
                        where  a.i_persona = b.i_persona
                        and    b.i_documentoid = v_documento
                        and    b.i_tipodocid = v_tipdoc
                        and    (
                               a.x_nombre = v_nombres or
                               instr(v_nombres, substr(a.x_nombre,1,3))>0 or 
                               system.fonetico(a.x_nombre) = system.fonetico(v_nombres)    
                               );  
                                     
                        return(v_ipersona);
                              
                     end if;
                        
                 end if;
                               
              end if;
                
        end;
          
    else
    
        v_ipersona := null;        
        return(v_ipersona);            
            
    end if;
    
  end;  
  
end;
